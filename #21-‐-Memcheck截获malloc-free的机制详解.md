## Memcheck截获malloc/free的机制详解

### 一、函数拦截机制 (Function Interception)

Valgrind使用了**函数重定向（Function Redirection）**机制来截获malloc/free等内存分配函数：

#### 1. **符号重定向系统**

在vg_replace_malloc.c中，使用了`VG_REPLACE_FUNCTION_EZU`等宏来定义替换函数：

```c
#define ALLOC_or_NULL(soname, fnname, vg_replacement) \
   void* VG_REPLACE_FUNCTION_EZU(10010,soname,fnname) (SizeT n); \
   void* VG_REPLACE_FUNCTION_EZU(10010,soname,fnname) (SizeT n)  \
   { \
      void* v; \
      DO_INIT; \
      v = (void*)VALGRIND_NON_SIMD_CALL1( info.tl_##vg_replacement, n ); \
      return v; \
   }
```

**工作原理：**

- `VG_REPLACE_FUNCTION_EZU(10010, VG_Z_LIBC_SONAME, malloc)` 会生成一个特殊命名的函数：`_vgr10010ZU_libcZdsoZa_malloc`
- 这个名称使用了**Z-编码**（类似GHC的编码方案），其中：
  - `_vgr` = 替换函数前缀
  - `10010` = 行为等价类标签
  - `ZU` = 表示soname编码，函数名未编码
  - `libcZdsoZa` = Z-编码的"libc.so*"（. 变成 Zd，* 变成 Za）
  - `malloc` = 原始函数名

#### 2. **动态链接器劫持**

- 替换函数被编译到`vgpreload_memcheck-<platform>.so`预加载库中
- Valgrind在启动时通过`LD_PRELOAD`机制（Linux）将这个库加载到进程地址空间
- 当动态链接器解析符号时，Valgrind的重定向引擎会：
  - 识别特殊命名的替换函数
  - 将对`libc.so`中`malloc`的调用重定向到替换函数
  - 这个过程对用户代码完全透明

### 二、内存管理架构

#### 1. **双层内存分配结构**

Memcheck的内存管理分为两层：

```
用户调用malloc()
    ↓
替换函数 (vg_replace_malloc.c)
    ↓
VALGRIND_NON_SIMD_CALL1(info.tl_malloc, n)
    ↓
MC_(malloc) (mc_malloc_wrappers.c)
    ↓
MC_(new_block)
    ↓
VG_(cli_malloc) - 实际分配内存
```

在mc_malloc_wrappers.c中：

```c
void* MC_(new_block) ( ThreadId tid,
                       Addr p, SizeT szB, SizeT alignB,
                       Bool is_zeroed, MC_AllocKind kind,
                       VgHashTable *table)
{
   MC_Chunk* mc;
   
   // 通过Valgrind的核心分配器获取实际内存
   p = (Addr)VG_(cli_malloc)( alignB, szB );
   
   // 创建影子块（元数据）
   mc = create_MC_Chunk (tid, p, szB, kind);
   
   // 添加到malloc列表中追踪
   VG_(HT_add_node)( table, mc );
   
   // 设置内存状态（已定义或未定义）
   if (is_zeroed)
      MC_(make_mem_defined)( p, szB );
   else
      MC_(make_mem_undefined_w_otag)( p, szB, ecu | MC_OKIND_HEAP );
   
   return (void*)p;
}
```

#### 2. **MC_Chunk元数据结构**

在mc_include.h中定义：

```c
typedef struct _MC_Chunk {
   struct _MC_Chunk* next;        // 哈希表链表指针
   Addr         data;             // 实际分配的内存块地址
   SizeT        szB : (sizeof(SizeT)*8)-2;  // 请求的大小
   MC_AllocKind allockind : 2;    // 分配类型 (malloc/new/new[])
   ExeContext*  where[0];         // 变长数组，记录分配/释放栈
} MC_Chunk;
```

**关键数据结构：**
- `MC_(malloc_list)` - 哈希表，存储所有活跃的已分配块
- `freed_list_start[2]` - 双队列存储已释放块（大块/小块）

#### 3. **Redzone保护机制**

每个分配的内存块都带有Redzone（默认16字节）：

```
[Redzone前] [用户数据] [Redzone后]
  16字节      N字节      16字节
   (不可访问)  (可访问)   (不可访问)
```

在分配时：
```c
// 前redzone标记为不可访问
MC_(make_mem_noaccess)( a_new-MC_(Malloc_Redzone_SzB), 
                        MC_(Malloc_Redzone_SzB) );
// 后redzone标记为不可访问
MC_(make_mem_noaccess)( a_new+new_szB, MC_(Malloc_Redzone_SzB));
```

### 三、Free机制与延迟释放队列

在mc_malloc_wrappers.c中：

```c
static void die_and_free_mem ( ThreadId tid, MC_Chunk* mc, SizeT rzB )
{
   // 1. 可选的填充已释放内存（便于检测use-after-free）
   if (MC_(clo_free_fill) != -1) {
      VG_(memset)((void*)mc->data, MC_(clo_free_fill), mc->szB);
   }

   // 2. 将整个块（包括redzone）标记为不可访问
   MC_(make_mem_noaccess)( mc->data-rzB, mc->szB + 2*rzB );

   // 3. 记录释放栈
   MC_(set_freed_at) (tid, mc);
   
   // 4. 加入延迟释放队列而非立即释放
   add_to_freed_queue ( mc );
}
```

**延迟释放队列的作用：**
- 被free的内存不会立即返回给系统
- 保存在`freed_list_start[2]`队列中
- 当队列体积超过`--freelist-vol`参数时才真正释放
- 这样可以检测到use-after-free错误

### 四、内存状态跟踪

Memcheck维护影子内存（Shadow Memory）来跟踪每个字节的状态：

1. **V-bits（有效性位）** - 每个bit跟踪对应bit是否已初始化
2. **A-bits（可访问性位）** - 每个字节跟踪是否可访问

```c
// 标记为已定义（已初始化）
MC_(make_mem_defined)( p, szB );

// 标记为未定义（未初始化）+ 来源标记
MC_(make_mem_undefined_w_otag)( p, szB, ecu | MC_OKIND_HEAP );

// 标记为不可访问
MC_(make_mem_noaccess)( p, szB );
```

### 五、完整流程示例

**malloc调用流程：**
```
1. 用户代码: ptr = malloc(100);
   ↓
2. 动态链接器将调用重定向到 vgpreload_memcheck.so
   ↓
3. _vgr10010ZU_libcZdsoZa_malloc(100)
   ↓
4. VALGRIND_NON_SIMD_CALL1(info.tl_malloc, 100)
   [进入Valgrind工具层]
   ↓
5. MC_(malloc)(tid, 100)
   ↓
6. MC_(new_block)(...):
   - 调用VG_(cli_malloc)分配116字节 (100 + 2*8 redzone)
   - 创建MC_Chunk记录元数据
   - 标记redzone为不可访问
   - 标记用户区域为未初始化
   - 加入malloc_list哈希表
   ↓
7. 返回用户指针（跳过前redzone）
```

**free调用流程：**
```
1. 用户代码: free(ptr);
   ↓
2. 重定向到替换函数
   ↓
3. MC_(handle_free)(tid, ptr, ...)
   ↓
4. 从malloc_list中查找MC_Chunk
   ↓
5. die_and_free_mem():
   - 可选填充0xDD模式
   - 标记整块为不可访问（捕获use-after-free）
   - 记录free栈跟踪
   - 加入freed_list延迟队列
   ↓
6. 当队列满时，真正调用VG_(cli_free)释放最老的块
```

### 六、关键特性总结

1. **透明拦截** - 通过符号重定向，无需修改源代码
2. **元数据追踪** - 每个块都有MC_Chunk记录分配信息
3. **Redzone保护** - 检测缓冲区溢出
4. **延迟释放** - 检测use-after-free
5. **影子内存** - 追踪每个字节的初始化和可访问状态
6. **栈跟踪** - 记录分配/释放位置，便于错误报告

这套机制使得Memcheck能够在运行时检测内存泄漏、越界访问、重复释放、使用未初始化内存等各种内存错误。