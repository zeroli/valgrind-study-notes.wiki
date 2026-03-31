## Valgrind Memory Arena 设计详解 & `malloc(n)` 调用路径 Walkthrough

所有核心代码位于 m_mallocfree.c。

---

### 一、整体架构

Valgrind **不使用 sbrk/brk**，而是通过 **mmap** 直接向操作系统申请匿名内存页，自己实现了一套完整的堆管理器。这套管理器的核心概念是 **Arena（竞技场）**。

#### 1.1 五大 Arena

定义于 pub_core_mallocfree.h：

| ArenaId | 名称 | 用途 |
|---------|------|------|
| `VG_AR_CORE` (0) | core | Valgrind 核心和工具的通用分配 |
| `VG_AR_DINFO` (1) | dinfo | 调试信息（符号表、行号、CFI 等）存储 |
| `VG_AR_CLIENT` (2) | client | 客户端程序的 malloc/free（工具替代 glibc malloc 时使用） |
| `VG_AR_DEMANGLE` (3) | demangle | C++ demangler 使用 |
| `VG_AR_TTAUX` (4) | ttaux | Translation Table/Translation Cache 辅助结构 |

全局定义为一个静态数组（[m_mallocfree.c L559](coregrind/m_mallocfree.c#L559)）：
```c
static Arena vg_arena[VG_N_ARENAS];  // VG_N_ARENAS == 5
```

#### 1.2 Arena 结构体

```c
typedef struct {
    const HChar* name;           // 名称（如 "core"）
    Bool         clientmem;      // 是否分配在客户端地址空间
    SizeT        rz_szB;         // Red zone 大小（字节）
    SizeT        min_sblock_szB; // Superblock 最小大小（如 4MB）
    SizeT        min_unsplittable_sblock_szB; // 不可分裂超级块最小阈值
    
    Block*       freelist[N_MALLOC_LISTS];  // 112 条空闲链表
    
    Superblock** sblocks;         // 有序 Superblock 指针数组
    SizeT        sblocks_size;    // 数组容量
    SizeT        sblocks_used;    // 数组已用
    Superblock*  sblocks_initial[50]; // 内联初始数组（避免 bootstrap 问题）
    Superblock*  deferred_reclaimed_sb; // 延迟回收的超级块
    
    // 永久分配器
    Addr         perm_malloc_current;
    Addr         perm_malloc_limit;
    
    // 统计字段...
} Arena;
```

---

### 二、三层内存结构

```
Arena
 └── Superblock (mmap 获得的大块内存，4MB 起)
      └── Block (具体的分配单元)
```

#### 2.1 Superblock（超级块）

```c
typedef struct _Superblock {
    SizeT n_payload_bytes;            // 有效载荷字节数
    struct _Superblock* unsplittable; // NULL=可分裂，非NULL=不可分裂
    UByte padding[...];               // 对齐填充
    UByte payload_bytes[0];           // 柔性数组，实际 Block 们在这里
} Superblock;
```

- 通过 `mmap` 分配，大小至少 `min_sblock_szB`（core arena 为 4MB）
- 页对齐，`payload_bytes` 也保持 `VG_MIN_MALLOC_SZB` 对齐
- **可分裂**(splittable)：小于阈值的超级块，内部可放多个 Block
- **不可分裂**(unsplittable)：大分配（> 4MB+1）单独一个超级块，仅含一个 Block，free 时直接 munmap

#### 2.2 Block（块）--- 在使用中

```
 ┌──────────────────────────────────────────────────────────────┐
 │ [cost center]  │  bszB_lo  │  rz_lo  │  PAYLOAD  │  rz_hi  │  bszB_hi  │
 │  (0 or 8/16B)  │ sizeof(SizeT) │  rz_szB  │   (用户数据)  │  rz_szB  │ sizeof(SizeT) │
 └──────────────────────────────────────────────────────────────┘
```

- `bszB_lo` / `bszB_hi`：块总大小，**最低位=0** 表示 in-use
- `rz_lo` / `rz_hi`：红区(redzone)，填充魔数用于检测越界写
- 红区魔数：`lo: (Addr & 0xff) ^ 0x31`，`hi: (Addr & 0xff) ^ 0x7c`

#### 2.3 Block --- 空闲时

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │ [cost center] │  bszB_lo  │  prev_ptr  │ (excess rz) │ payload │ (excess rz) │ next_ptr │ bszB_hi │
 └──────────────────────────────────────────────────────────────────────┘
```

- `bszB` 最低位=1 表示 free
- `prev_ptr` 和 `next_ptr` 复用红区空间，组成双向循环链表
- 这就是为什么 `rz_szB >= sizeof(void*)`

#### 2.4 大小关系

```
bszB = pszB + 2*sizeof(SizeT) + 2*rz_szB [+ hp_overhead_szB]
```

64 位平台最小开销为 32 字节（不开 heap profiling 时）。

---

### 三、Freelist 设计（112 条分级空闲链表）

`N_MALLOC_LISTS = 112`，由函数 `pszB_to_listNo()` 将 payload 大小映射到链表编号：

| 链表编号 | 大小范围 | 映射策略 |
|----------|----------|----------|
| 0 ~ 63 | `n * VG_MIN_MALLOC_SZB`（精确） | 小块直接索引，O(1) |
| 64 ~ 87 | 指数增长，因子 1.05 ~ 1.10 | 中等块 |
| 88 ~ 99 | 指数增长，因子 1.10 ~ 1.20 | 较大块 |
| 100 ~ 111 | 指数增长，因子 1.20 | 大块到无限大 |

每条链表是**双向循环链表**。`swizzle()` 函数会尝试将链表头指向低地址块，减少碎片化。

---

### 四、`malloc(n)` 完整调用路径 Walkthrough

假设用户在 Valgrind 的核心代码中调用 `VG_(malloc)("some_cc", n)`。

#### Step 0: 入口 — `VG_(malloc)`

```c
// m_mallocfree.c L2714
void* VG_(malloc)(const HChar* cc, SizeT nbytes) {
    return VG_(arena_malloc)(VG_AR_CORE, cc, nbytes);
}
```

简单转发到 `VG_(arena_malloc)`，指定 arena 为 `VG_AR_CORE`。

#### Step 1: `VG_(arena_malloc)` — 初始化检查

```c
void* VG_(arena_malloc)(ArenaId aid, const HChar* cc, SizeT req_pszB) {
    ensure_mm_init(aid);        // 确保 arena 已初始化
    a = arenaId_to_ArenaP(aid); // 获取 Arena 结构体指针
```

`ensure_mm_init()` 是懒初始化——第一次调用时才初始化：
- **非 client arena**：初始化 CORE(4MB sblock)、DINFO(1MB)、DEMANGLE(64KB)、TTAUX(64KB)
- **client arena**：初始化 CLIENT(4MB sblock)，红区大小由工具决定

#### Step 2: 对齐请求大小

```c
    req_pszB = align_req_pszB(req_pszB);  // 向上对齐到 VG_MIN_MALLOC_SZB (16字节)
    req_bszB = pszB_to_bszB(a, req_pszB); // payload → block size（加上管理开销）
```

例如 `malloc(100)`:
- `req_pszB = align(100) = 112` (向上到 16 的倍数)
- `req_bszB = 112 + 2*8 + 2*8 = 144` (64位下，rz=8)

#### Step 3: 扫描空闲链表

```c
    for (lno = pszB_to_listNo(req_pszB); lno < N_MALLOC_LISTS; lno++) {
        b = a->freelist[lno];
        if (NULL == b) continue;  // 空链表，跳过
        while (True) {
            b_bszB = get_bszB(b);
            if (b_bszB >= req_bszB) goto obtained_block;  // 找到了！
            b = get_next_b(b);
            if (b == a->freelist[lno]) break; // 转了一圈，没有
            // 每级最多搜100次就跳到下一级（避免过度扫描）
        }
    }
```

逻辑：
1. 根据请求大小算出起始链表号（如 `pszB=112` → `listNo=7`）
2. 从该链表开始向上扫描
3. 在每条链表中遍历节点，找到 `bszB >= req_bszB` 的块
4. 每条链表最多搜 100 个节点就升级到更大的链表（防止 O(n) 退化）

#### Step 4: 没有空闲块 → 分配新 Superblock

```c
    new_sb = newSuperblock(a, req_bszB);
```

`newSuperblock()` 做的事情：
1. **触发延迟回收**：遍历所有 5 个 arena，将 `deferred_reclaimed_sb` 真正 munmap 掉
2. 计算大小：`cszB = max(req_bszB + sizeof(Superblock), min_sblock_szB)`，页对齐
3. 判断是否 unsplittable：`cszB >= min_unsplittable_sblock_szB`
4. **mmap 分配**：
   - client arena → `VG_(am_mmap_client_heap)()`（可能失败返回 NULL）
   - 非 client → `VG_(am_mmap_anon_float_valgrind)()`（失败则 abort）

然后将新 Superblock 插入 `a->sblocks[]` 有序数组（按地址排序，支持后续二分查找 `findSb()`）。

将新 Superblock 的全部 payload 做成一个大 Free Block 挂到对应链表上：
```c
    b = (Block*)&new_sb->payload_bytes[0];
    mkFreeBlock(a, b, new_sb->n_payload_bytes, lno);
```

#### Step 5: `obtained_block` — 从找到的块中分配

```c
  obtained_block:
    b_bszB = get_bszB(b);          // 实际块大小
    frag_bszB = b_bszB - req_bszB; // 剩余碎片
```

**情况 A — 可以分裂**：`frag_bszB >= min_useful_bszB(a)` 且超级块可分裂

```c
    unlinkBlock(a, b, lno);                          // 从空闲链表摘除
    mkInuseBlock(a, b, req_bszB);                    // 前半部分标记为 in-use
    mkFreeBlock(a, &b[req_bszB], frag_bszB, ...);   // 后半部分做成新 free block
```

视觉上：
```
Before: [==========FREE_BLOCK==========]
After:  [==IN_USE==][====FREE_FRAG====]
```

**情况 B — 不值得分裂**：剩余太小或超级块 unsplittable

```c
    unlinkBlock(a, b, lno);       // 从空闲链表摘除
    mkInuseBlock(a, b, b_bszB);   // 整块标记为 in-use（有少量内部碎片）
```

#### Step 6: `mkInuseBlock` — 设置块元数据

```c
static void mkInuseBlock(Arena* a, Block* b, SizeT bszB) {
    set_bszB(b, mk_inuse_bszB(bszB));  // 写入大小，最低位=0 (in-use)
    set_prev_b(b, NULL);                // 清除链表指针
    set_next_b(b, NULL);
    // 填充红区魔数（非 client arena）
    for (i = 0; i < a->rz_szB; i++) {
        set_rz_lo_byte(b, i, (Addr)b & 0xff) ^ 0x31);
        set_rz_hi_byte(b, i, (Addr)b & 0xff) ^ 0x7c);
    }
}
```

#### Step 7: 更新统计 & 返回 payload 指针

```c
    SizeT loaned = bszB_to_pszB(a, b_bszB);
    add_one_block_to_stats(a, loaned);   // 更新 bytes_on_loan 等统计

    v = get_block_payload(a, b);         // Block 起始地址 + overhead_szB_lo
    vg_assert(((Addr)v) & (VG_MIN_MALLOC_SZB-1)) == 0); // 对齐校验
    return v;
```

`get_block_payload` 跳过块头部的管理区域：
```c
static UByte* get_block_payload(Arena* a, Block* b) {
    return (UByte*)b + hp_overhead_szB() + sizeof(SizeT) + a->rz_szB;
}
```

返回的指针就是用户可用的内存起始地址。

---

### 五、综合图示

一次 `VG_(malloc)("cc", 100)` 的完整数据流：

```
VG_(malloc)("cc", 100)
  │
  ▼
VG_(arena_malloc)(VG_AR_CORE, "cc", 100)
  │
  ├─ ensure_mm_init(VG_AR_CORE)         // 懒初始化
  ├─ req_pszB = 112 (align to 16)
  ├─ req_bszB = 144 (+ overhead 32)
  │
  ├─ for lno = 7..111:                   // 扫描 freelist
  │   ├─ freelist[7] == NULL → skip
  │   ├─ freelist[8] has block (bszB=160) → ≥144 → goto obtained_block!
  │   └─ ...
  │
  ├─ [if no block found]:
  │   ├─ newSuperblock(a, 144)
  │   │   ├─ deferred_reclaimSuperblock() for all arenas
  │   │   ├─ cszB = max(144+sizeof(SB), 4MB) = 4MB
  │   │   ├─ mmap(4MB)
  │   │   └─ return Superblock*
  │   ├─ insert into a->sblocks[] (sorted)
  │   └─ mkFreeBlock(全部payload)
  │
  ├─ obtained_block:
  │   ├─ frag = 160 - 144 = 16 → < min_useful_bszB(32) → 不分裂
  │   ├─ unlinkBlock(a, b, 8)
  │   ├─ mkInuseBlock(a, b, 160)
  │   │   ├─ set_bszB(b, 160)         // 低位=0 → in-use
  │   │   └─ fill redzones with magic
  │   └─ update stats
  │
  └─ return (UByte*)b + 24             // = payload 起始地址 (64-bit: 8+8+8)
```

---

### 六、关键设计特点总结

1. **无 sbrk 依赖**：完全基于 mmap/munmap，与系统 malloc 完全隔离
2. **分级空闲链表**（112 条）：小块精确索引 O(1)，大块对数分级，平衡了搜索效率和碎片率
3. **双向循环链表 + swizzle**：通过 `swizzle()` 倾向复用低地址块，减少碎片
4. **Superblock 有序数组 + 二分查找**：`findSb()` 可以 O(log n) 定位 Block 所属的 Superblock
5. **Unsplittable Superblock**：大分配直接占用整个超级块，free 时直接 munmap 归还 OS，避免线性 realloc 导致二次方内存使用
6. **延迟回收 (deferred reclaim)**：free 时不立即 munmap，推迟到下次 newSuperblock 时统一回收，减少系统调用
7. **Red zone 检测**：在分配块前后填充魔数，free 时校验，捕获越界写
8. **Heap profiling 支持**：可选的 cost-center 字段跟踪每个分配点的内存使用