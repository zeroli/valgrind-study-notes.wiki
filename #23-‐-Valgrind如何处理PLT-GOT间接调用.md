## Valgrind如何处理PLT/GOT间接调用

您的问题非常准确！在动态链接的情况下，调用malloc确实不是直接call绝对地址，而是通过PLT/GOT机制。Valgrind通过**间接跳转处理机制（xindir）**来解决这个问题。

---

### 一、典型的PLT/GOT调用流程

在动态链接的程序中，对malloc的调用实际上是这样的：

```
程序代码：
    call malloc@plt        ← 调用PLT中的桩代码

PLT表项（malloc@plt）：
    jmp *malloc@GOT        ← 间接跳转到GOT表项

GOT表项（malloc@GOT）：
    初次调用: 指向动态链接器解析代码
    解析后:   指向 libc.so 中真正的 malloc 地址
```

---

### 二、Valgrind的处理机制

#### 阶段1：翻译call指令（直接调用）

在guest_amd64_toIR.c中，当VEX遇到`call malloc@plt`时：

```c
// 直接call到已知地址（如call 0x400500）
case 0xE8: /* call Jv */
   d64 = (guest_RIP_bbstart+delta+1) + getSDisp32(delta);
   delta += 4;
   ...
   jmp_lit(dres, Ijk_Call, d64);  // ← Ijk_Call 表示这是call指令
```

- **重定向查询**：在翻译前，`VG_(translate)`会查询`0x400500`（PLT地址）是否被重定向
- **结果**：PLT地址本身通常**不会被重定向**（重定向的是最终的malloc地址）
- **翻译**：直接翻译PLT中的代码

#### 阶段2：翻译PLT中的jmp指令（间接跳转）

PLT表项中的代码通常是：

```asm
<malloc@plt>:
    jmp *0x601018    ; 间接跳转，从GOT表读取目标地址
```

在guest_amd64_toIR.c中：

```c
case 4: /* jmp Ev (memory indirect) */
   sz = 8;
   t3 = newTemp(Ity_I64);
   assign(t3, loadLE(Ity_I64, mkexpr(addr)));  // ← 从GOT读取目标地址
   jmp_treg(dres, Ijk_Boring, t3);              // ← 间接跳转到t3
   // 注意：这里是 Ijk_Boring，不是 Ijk_Call
```

**关键点：**
- VEX生成的IR会从GOT表**动态加载**目标地址到临时变量`t3`
- 然后执行**间接跳转**到`t3`中的地址
- 这个地址在**运行时**才确定

#### 阶段3：处理间接跳转（xindir dispatcher）

生成的JIT代码会包含对`VG_(disp_cp_xindir)`的调用。在dispatch-amd64-linux.S中：

```asm
VG_(disp_cp_xindir):
    /* 从guest state读取要跳转的地址 */
    movq    OFFSET_amd64_RIP(%rbp), %rax    // rax = GOT中读出的地址
    
    /* 在快速查找缓存中查找这个地址的翻译 */
    // Compute hash: VG_TT_FAST_HASH(guest)
    movq    %rax, %r9
    shrq    $VG_TT_FAST_BITS, %r9
    xorq    %rax, %r9
    andq    $VG_TT_FAST_MASK, %r9
    
    // Get cache set
    shlq    $VG_FAST_CACHE_SET_BITS, %r9
    movabsq $VG_(tt_fast), %r10
    leaq    (%r10, %r9), %r9
    
    // Try way 0
    cmpq    %rax, FCS_g0(%r9)       // 比较目标地址
    jnz     1f
    jmp     *FCS_h0(%r9)            // ← 命中！直接跳转到JIT代码
    
1:  // try way 1, 2, 3...
    ...
    
4:  // 快速缓存未命中
    movq    $VG_TRC_INNER_FASTMISS, %rax
    jmp     postamble                // ← 返回scheduler处理
```

**这里就是关键**：当从GOT读取的地址是`0x7ffff7a5b000`（libc.so中的malloc）时：

1. `xindir` dispatcher查找`0x7ffff7a5b000`的翻译
2. 如果缓存未命中，返回`VG_TRC_INNER_FASTMISS`
3. Scheduler调用`handle_tt_miss()`

#### 阶段4：翻译真正的目标（重定向生效）

在scheduler.c中：

```c
case VG_TRC_INNER_FASTMISS:
    vg_assert(dispatch_ctr >= 0);
    handle_tt_miss(tid);  // ← 处理翻译缺失
    break;
```

`handle_tt_miss()`会：
1. 读取`guest_RIP`（即`0x7ffff7a5b000`）
2. 调用`VG_(translate)(0x7ffff7a5b000, ...)`
3. **这次才真正查询重定向**：
   ```c
   Addr tmp = VG_(redir_do_lookup)(0x7ffff7a5b000, &isWrap);
   // 返回: 0x4001234 (vgpreload_memcheck.so中的替换函数)
   ```
4. 翻译`0x4001234`（替换函数）的代码
5. 缓存结果：`VG_(tt_fast)[hash] = {guest: 0x7ffff7a5b000, host: JIT代码地址}`

#### 阶段5：后续调用（直接命中）

下次再通过PLT/GOT调用malloc时：
1. PLT代码：`jmp *GOT` → 仍然跳到`0x7ffff7a5b000`
2. `xindir` dispatcher：查找缓存
3. **缓存命中**：`VG_(tt_fast)[hash].guest == 0x7ffff7a5b000`
4. 直接跳转：`jmp *VG_(tt_fast)[hash].host` → 执行替换函数的JIT代码
5. **零开销**：完全在JIT代码中完成，不经过scheduler

---

### 三、完整流程图

```
第一次调用 malloc():
┌──────────────────────────────────────────────────────┐
│ 1. 程序: call malloc@plt (0x400500)                 │
│    ↓ [VEX翻译，无重定向]                             │
│ 2. PLT: jmp *malloc@GOT (读取GOT得到0x7ffff7a5b000) │
│    ↓ [VEX翻译为间接跳转]                             │
│ 3. JIT代码: 调用 VG_(disp_cp_xindir)                │
│    ↓                                                  │
│ 4. xindir: 查找 0x7ffff7a5b000 的翻译              │
│    ↓ [缓存未命中]                                    │
│ 5. 返回 VG_TRC_INNER_FASTMISS                       │
│    ↓                                                  │
│ 6. Scheduler: handle_tt_miss(tid)                   │
│    ↓                                                  │
│ 7. VG_(translate)(0x7ffff7a5b000)                   │
│    ↓ [查询重定向]                                    │
│ 8. VG_(redir_do_lookup)(0x7ffff7a5b000)             │
│    → 返回 0x4001234 (vgpreload中的替换函数)         │
│    ↓                                                  │
│ 9. 翻译 0x4001234 的代码 → 生成JIT代码              │
│    ↓                                                  │
│10. 缓存: tt_fast[hash] = {0x7ffff7a5b000 → JIT地址} │
│    ↓                                                  │
│11. 执行替换函数的JIT代码                             │
└──────────────────────────────────────────────────────┘

后续调用 malloc():
┌──────────────────────────────────────────────────────┐
│ 1. 程序: call malloc@plt                            │
│    ↓                                                  │
│ 2. PLT: jmp *GOT → 0x7ffff7a5b000                   │
│    ↓                                                  │
│ 3. xindir: 查找缓存                                  │
│    ↓ [命中！]                                        │
│ 4. 直接: jmp *cached_JIT_address                    │
│    ↓                                                  │
│ 5. 执行替换函数（无需经过scheduler）                 │
└──────────────────────────────────────────────────────┘
```

---

### 四、关键技术总结

| 机制 | 作用 | 时机 |
|------|------|------|
| **PLT/GOT** | 动态链接的间接调用 | 程序编译时 |
| **VEX间接跳转** | 翻译`jmp *reg/mem` | IR生成时 |
| **xindir dispatcher** | 查找间接跳转目标的翻译 | JIT执行时 |
| **Fast Cache** | 缓存guest→host映射 | 首次翻译后 |
| **重定向查询** | 在真正翻译目标地址时才查询 | 翻译缺失时 |

### 五、为什么这样设计？

1. **延迟解析**：只有在实际执行到具体地址时才查询重定向，而不是翻译PLT时
2. **透明性**：无需特殊处理PLT/GOT，间接跳转机制自然处理
3. **高效缓存**：一旦建立映射（libc的malloc → 替换函数），后续调用零开销
4. **动态适应**：即使GOT表被修改（如RELRO之前），也能正确处理

这就是Valgrind巧妙处理PLT/GOT间接调用的完整机制！