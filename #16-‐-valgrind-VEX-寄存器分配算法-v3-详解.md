## Valgrind VEX 寄存器分配算法 v3 详解

### 一、概述

Valgrind的寄存器分配算法v3是在host_generic_reg_alloc3.c中实现的**目标架构无关的寄存器分配器**。相比版本2，它具有以下特点：

- **执行速度更快**
- **可能产生稍微次优的溢出决策**
- **于2017年由Ivo Raisr开发**

### 二、核心数据结构

#### 2.1 VRegState - 虚拟寄存器状态
```c
typedef struct {
    Short live_after;              // 活跃范围开始指令号
    Short dead_before;             // 活跃范围结束指令号（不含）
    HRegClass reg_class;           // 寄存器类别
    
    enum { Unallocated,            // 未分配
           Assigned,               // 已分配到真实寄存器
           Spilled } disp;         // 已溢出到栈
    
    HReg rreg;                     // 分配的真实寄存器
    UShort spill_offset;           // 溢出槽偏移量
    
    HReg coalescedTo;              // 合并到的目标虚拟寄存器
    HReg coalescedFirst;           // 合并链中的第一个虚拟寄存器
    Short effective_dead_before;   // 合并后的有效死亡边界
} VRegState;
```

#### 2.2 RRegState - 真实寄存器状态
```c
typedef struct {
    enum { Free,      // 空闲
           Bound,     // 绑定到虚拟寄存器
           Reserved   // 为指令保留
         } disp;
    
    HReg vreg;              // 绑定的虚拟寄存器
    Bool eq_spill_slot;     // 是否与溢出槽内容相同
} RRegState;
```

#### 2.3 RRegLRState - 真实寄存器活跃范围
记录真实寄存器的硬件活跃范围（例如指令直接使用的物理寄存器）。

### 三、算法执行阶段

算法分为**5个主要阶段**：

---

#### **Stage 0: 初始化状态**
- 初始化所有虚拟寄存器为 `Unallocated`
- 初始化所有真实寄存器为 `Free`
- 设置真实寄存器活跃范围数组

---

#### **Stage 1: 扫描输入指令**

遍历所有指令，完成以下任务：

1. **计算每条指令的寄存器使用信息**（`HRegUsage`）
   - 识别读取、写入、修改的虚拟寄存器
   - 识别使用的真实寄存器

2. **计算虚拟寄存器活跃范围**
   ```
   - live_after: 首次写入指令
   - dead_before: 最后使用后的下一条指令
   ```

3. **计算真实寄存器活跃范围**
   - 记录硬件寄存器被指令直接使用的区间

4. **检测 MOV 指令**
   - 标记虚拟寄存器间的 MOV 指令用于后续合并优化

---

#### **Stage 2: MOV 合并准备**

**寄存器合并优化**（Register Coalescing）：

- **目标**：消除不必要的 `MOV v1, v2` 指令
- **条件**：
  - `v1` 的活跃范围在此处结束（`dead_before == ii + 1`）
  - `v2` 的活跃范围在此处开始（`live_after == ii`）
  - 活跃范围相邻
  
- **操作**：
  - 将 `v1` 标记为合并到 `v2`
  - 更新有效死亡边界为合并后的值
  - 记录合并链的头部用于后续处理

```c
vs_st->coalescedTo = vregD;
vd_st->coalescedFirst = vregS; 
vreg_state[head].effective_dead_before = vd_st->dead_before;
```

---

#### **Stage 3: 分配溢出槽**

**基于秩的溢出槽分配**（Rank-based spill slot allocation）：

1. **溢出槽规格**：
   - 每个溢出槽 **8 字节**
   - `Flt64/Vec128` 需要 **2个连续槽**（16字节对齐）
   - `Vec256` 需要 **4个连续槽**（32字节对齐）

2. **分配策略**：
   - 使用 `ss_busy_until_before[]` 数组跟踪每个溢出槽的占用情况
   - 为每个虚拟寄存器找到最低编号的可用溢出槽
   - 更新溢出槽占用到虚拟寄存器的 `effective_dead_before`

3. **溢出槽地址计算**：
   ```c
   spill_offset = guest_sizeB * 3 + ss_no * 8
   ```
   结构：`[Guest State][Shadow 1][Shadow 2][Spill Area]`

4. **合并链处理**：
   - 合并链中的所有虚拟寄存器**共享同一溢出槽**

---

#### **Stage 4: 处理指令**

这是核心阶段，逐条处理指令：

##### 4.1 保留和释放真实寄存器

如果真实寄存器进入硬件活跃范围且当前被占用：
- **情况1**：占用的虚拟寄存器未被当前指令使用 → **溢出该虚拟寄存器**
- **情况2**：占用的虚拟寄存器被当前指令使用 → **移动到另一个空闲寄存器**

```c
if (rreg_lrs->lr_current->live_after <= ii 
    && ii < rreg_lrs->lr_current->dead_before) {
    // 需要保留此真实寄存器
    if (!used_by_instr) {
        spill_vreg(...);
    } else {
        move_to_free_rreg(...);
    }
    rreg->disp = Reserved;
}
```

##### 4.2 直接重载优化

如果指令**只读取一个已溢出的虚拟寄存器**且**这是最后一次使用**：
- 尝试将指令转换为**直接从溢出槽读取**的形式
- 避免不必要的重载操作（仅适用于 x86/amd64/s390x）

##### 4.3 分配虚拟寄存器

对于指令使用的每个虚拟寄存器：

1. **Unallocated** → 找到或创建空闲真实寄存器
2. **Assigned** → 直接使用已分配的寄存器
3. **Spilled** → 找到空闲寄存器并**生成重载指令**

**查找或创建空闲寄存器**宏：
```c
FIND_OR_MAKE_FREE_RREG(ii, v_idx, reg_class, reserve_phase)
```

##### 4.4 完成 MOV 合并

如果当前是合并的 MOV 指令：
- 将源虚拟寄存器的分配状态**转移到目标虚拟寄存器**
- **跳过该指令**（不输出）
- 释放源虚拟寄存器

```c
if (sameHReg(vs_st->coalescedTo, vregD)) {
    vd_st->disp = vs_st->disp;
    vd_st->rreg = vs_st->rreg;
    FREE_VREG(&vs_st);
    continue; // 跳过指令
}
```

##### 4.5 指令映射和输出

- 使用 `HRegRemap` 将虚拟寄存器映射到真实寄存器
- 调用 `mapRegs()` 修改指令
- 将修改后的指令添加到输出数组

##### 4.6 后指令清理

释放满足以下条件的寄存器：
- **Reserved** 状态且硬件活跃范围结束
- **Bound** 状态且绑定的虚拟寄存器活跃范围结束

---

### 四、关键算法和策略

#### 4.1 查找空闲寄存器

**启发式策略**（`find_free_rreg`）：

1. **优先级**：
   - 完全无硬件活跃范围的寄存器
   - 硬件活跃范围在虚拟寄存器之后的寄存器
   - 硬件活跃范围尽可能远的寄存器

2. **扫描顺序**：
   - **从后向前**扫描（caller-save寄存器优先）
   - 假设大多数虚拟寄存器是短生命周期

#### 4.2 选择溢出目标

**溢出选择策略**（`find_vreg_to_spill`）：

1. **约束**：
   - 不能溢出当前指令使用的虚拟寄存器
   - 必须是正确的寄存器类别

2. **启发式**：
   - 向前扫描**最多20条指令**
   - 选择**最远未使用**的虚拟寄存器
   - 距离相同时选择最先遇到的

```c
#define FEW_INSTRUCTIONS 20
for (ii = scan_forward_from; ii <= scan_forward_end; ii++) {
    if (HRegUsage__contains(&reg_usage[ii], vreg)) {
        distance = ii;
        if (distance >= distance_so_far) {
            vreg_to_spill = vreg;
        }
    }
}
```

#### 4.3 eq_spill_slot 优化

- 标记真实寄存器内容是否**与溢出槽相同**
- 避免不必要的溢出写入
- 当虚拟寄存器被写入时清除此标志

---

### 五、与v2版本的区别

| 特性 | v2 | v3 |
|------|----|----|
| **速度** | 较慢 | 更快 |
| **溢出质量** | 更优 | 可能稍差 |
| **合并优化** | 有限 | 改进的MOV合并 |
| **直接重载** | 支持 | 支持+优化 |
| **实现复杂度** | 较高 | 中等 |

---

### 六、性能优化技术

1. **寄存器合并**：消除冗余MOV指令
2. **直接重载**：直接从内存操作数读取
3. **eq_spill_slot**：避免冗余溢出
4. **向前扫描**：更智能的溢出选择
5. **caller-save优先**：适应短生命周期寄存器

---

### 七、总结

Valgrind的寄存器分配算法v3是一个**高效的线性扫描寄存器分配器**，通过以下特性实现快速分配：

- ✅ 单遍扫描指令流
- ✅ O(1)复杂度的寄存器状态查询
- ✅ 启发式的溢出决策
- ✅ 寄存器合并优化
- ✅ 目标架构无关设计

该算法在保持较高代码质量的同时，显著提升了编译速度，适合动态二进制翻译的实时性要求。