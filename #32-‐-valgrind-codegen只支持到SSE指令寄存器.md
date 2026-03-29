## 核心架构限制

从代码可以看到，**VEX的`HRegClass`枚举定义**只到 `HRcVec128`：

```c
// VEX/priv/host_generic_regs.h
typedef enum { 
   HRcINVALID=1,
   HRcInt32=3,
   HRcInt64=4,
   HRcFlt32=5,
   HRcFlt64=6,
   HRcVec64=7,
   HRcVec128=8,    // 最大只到这里！
   HrcLAST=HRcVec128
} HRegClass;
```

**没有 `HRcVec256` 或 `HRcVec512`**。

## 为什么这样设计？

### 1. **寄存器分配器的Spill机制**

VEX的寄存器分配器使用64位的spill slots。从 host_generic_reg_alloc3.c 可以看到：

```c
/* The spill slots are 64 bits in size. To spill a vreg of
   class Flt64 or Vec128, we'll need to find two adjacent spill slots.
   For Vec256, we'll need to find four adjacent slots. */

case HRcVec128:
    // 需要2个相邻的64位slots = 128位
    for (ss_no = 0; ss_no < N_SPILL64S - 1; ss_no += 2)
        if (ss_busy_until_before[ss_no + 0] <= live_after
         && ss_busy_until_before[ss_no + 1] <= live_after)
            break;
```

注释提到了**Vec256需要4个相邻slots**，但实际上`HRegClass`中根本**没有定义Vec256/Vec512**。

### 2. **架构通用性**

VEX需要支持多种CPU架构：
- x86/AMD64
- ARM/AArch64  
- MIPS
- PowerPC
- s390x

并非所有架构都有256位或512位的向量寄存器。将寄存器类扩展到Vec256/Vec512会：
- 破坏通用设计
- 增加各个后端的复杂度
- 对非x86架构没有意义

### 3. **实现成本太高**

要原生支持YMM/ZMM需要修改：
- `HRegClass`枚举和所有依赖它的代码
- 所有后端的寄存器分配器
- Spill/reload机制
- 指令选择逻辑
- 可能破坏ABI兼容性

对于一个成熟项目来说，这是**巨大的重构工程**。

### 4. **折衷方案：分片（Sharding）**

AVX-512的实现选择了**实用主义方案**：

```c
// VEX/priv/host_amd64_isel_AVX512.h
#define MULT512 4

typedef struct {
    HReg* vregmaps[MULT512];  // 用4个128位寄存器映射表示512位
    ...
} ISelEnv;
```

**将一个512位值拆成4个128位块**，每个块使用一个XMM虚拟寄存器：

```c
// 读ZMM2 → 4次128位load
for (i = 0; i < 4; i++) {
    am = AMD64AMode_IR(OFFB_ZMM2 + i*16, rbp);
    addInstr(env, AMD64Instr_SseLdSt(True, 16, dst[i], am));
}
```

## 对性能的影响

这种设计意味着：
- **单个AVX-512指令** → **多个SSE load/store指令**
- Guest state存储在内存（通过RBP访问），不能直接映射到host ZMM寄存器
- 增加了内存流量和指令数

但**优点**是：
- ✅ 不需要重写VEX核心
- ✅ 可以快速实现AVX-512支持
- ✅ 保持架构通用性
- ✅ 仍然可以正确模拟程序行为（Valgrind的首要目标）

## 总结

**不是技术上做不到，而是工程权衡的结果**。扩展到原生YMM/ZMM支持需要重构整个VEX基础设施，而"拆分"方案能以最小成本实现功能。Valgrind优先保证正确性而非极致性能，这个设计符合其目标。