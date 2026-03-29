## AVX 指令解码详解

### 一、指令整体结构

一条 AMD64 指令的一般格式为：

```
[Legacy Prefixes] [VEX/EVEX Prefix] [Escape Bytes] [Opcode] [ModR/M] [SIB] [Displacement] [Immediate]
```

AVX 指令使用 **VEX前缀** 替代了传统的 Legacy Prefix + REX + Escape Byte 的组合，将这些信息压缩编码到一个紧凑的前缀中。

---

### 二、解码的总体流程

从 guest_amd64_toIR.c 可以看到完整流程：

```
1. 吃掉 Legacy Prefixes（66, F2, F3, REX, 段前缀等）
2. 检测 VEX 前缀（0xC4 或 0xC5）
3. 解析 VEX 前缀中的字段 → 填入 pfx 位图
4. 确定 Escape 序列 (ESC_0F / ESC_0F38 / ESC_0F3A)
5. 读取 opcode 字节
6. 根据 escape + opcode 分发到对应的解码函数
```

**重要约束**：VEX前缀和REX前缀 **互斥**，不能同时出现。代码在 guest_amd64_toIR.c 中有检测：

```c
if ((pfx & PFX_VEX) && (pfx & PFX_REX))
    goto decode_failure; /* can't have both */
```

---

### 三、VEX 前缀的两种格式

#### 1. 三字节 VEX（0xC4 开头）

```
字节0: 0xC4    — VEX标识符
字节1: [R][X][B][m-mmmm]
字节2: [W][~vvvv][L][pp]
```

| 位域 | 位置（字节1） | 含义 |
|------|-------------|------|
| **R** | bit 7 | REX.R 的反转值。扩展 ModR/M.reg 字段到 4 位 |
| **X** | bit 6 | REX.X 的反转值。扩展 SIB.index 字段到 4 位 |
| **B** | bit 5 | REX.B 的反转值。扩展 ModR/M.rm 或 SIB.base 字段到 4 位 |
| **m-mmmm** | bit 4:0 | 隐含的 escape 字节，用 5 位编码 |

**m-mmmm 的含义**（对应 `Escape` 枚举）：

| m-mmmm 值 | 等价于 | 代码中的枚举 |
|-----------|--------|------------|
| `00001` | `0F` | `ESC_0F` |
| `00010` | `0F 38` | `ESC_0F38` |
| `00011` | `0F 3A` | `ESC_0F3A` |
| 其他 | 非法 → #UD | `goto decode_failure` |

解析代码（guest_amd64_toIR.c）：
```c
switch (vex1 & 0x1F) {
    case 1: esc = ESC_0F;   break;
    case 2: esc = ESC_0F38; break;
    case 3: esc = ESC_0F3A; break;
    default: goto decode_failure;
}
```

| 位域 | 位置（字节2） | 含义 |
|------|-------------|------|
| **W** | bit 7 | 操作数宽度。类似 REX.W，指示 64 位操作数 |
| **~vvvv** | bit 6:3 | 额外寄存器操作数（取反存储），4 位可编码 0-15 号寄存器 |
| **L** | bit 2 | 向量长度。`0`=128 位 (XMM)，`1`=256 位 (YMM) |
| **pp** | bit 1:0 | 隐含的 SIMD 前缀 |

**pp 的含义**：

| pp 值 | 等价于 | 对应 PFX |
|-------|--------|---------|
| `00` | 无前缀 | （无） |
| `01` | `0x66` | `PFX_66` |
| `10` | `0xF3` | `PFX_F3` |
| `11` | `0xF2` | `PFX_F2` |

**为什么pp很重要？** 在 SSE 指令中，同一个 opcode 配合不同的前缀代表不同的指令。例如：
- `0F 58` 无前缀 = `ADDPS`
- `66 0F 58` = `ADDPD`  
- `F3 0F 58` = `ADDSS`
- `F2 0F 58` = `ADDSD`

VEX 将这些前缀压缩编码到了 pp 字段中。

---

#### 2. 二字节 VEX（0xC5 开头）

```
字节0: 0xC5    — VEX标识符
字节1: [R][~vvvv][L][pp]
```

这是三字节 VEX 的 **简化版**，代码在 guest_amd64_toIR.c：

| 位域 | 位置 | 含义 |
|------|------|------|
| **R** | bit 7 | 同三字节 VEX |
| **~vvvv** | bit 6:3 | 同三字节 VEX |
| **L** | bit 2 | 同三字节 VEX |
| **pp** | bit 1:0 | 同三字节 VEX |

**隐含默认值**（二字节 VEX 省略了的字段）：
- `X = 1`（即 REX.X = 0）
- `B = 1`（即 REX.B = 0）
- `W = 0`（即 REX.W = 0）
- `m-mmmm = 00001`（即隐含 escape = `0F`）

因此**二字节 VEX 只能用于**：
- 不需要 REX.X、REX.B、REX.W 扩展的指令
- escape 序列为 `0F` 的指令

---

### 四、Valgrind 内部的 Prefix 位图

Valgrind 将解码后的所有前缀信息打包到一个 `UInt` 类型的位图中（guest_amd64_toIR.c）：

```c
typedef UInt Prefix;

// Legacy 前缀
#define PFX_ASO    (1<<0)    // 地址大小覆盖 (0x67)
#define PFX_66     (1<<1)    // 操作数大小覆盖/SIMD前缀 (0x66)

// REX 相关（VEX 中复用）
#define PFX_REX    (1<<2)    // REX 字节存在标记
#define PFX_REXW   (1<<3)    // W位：64位操作数
#define PFX_REXR   (1<<4)    // R位：扩展 ModRM.reg
#define PFX_REXX   (1<<5)    // X位：扩展 SIB.index
#define PFX_REXB   (1<<6)    // B位：扩展 ModRM.rm

// 其他 Legacy 前缀
#define PFX_LOCK   (1<<7)    // LOCK 前缀 (0xF0)
#define PFX_F2     (1<<8)    // REPNE/SIMD前缀 (0xF2)
#define PFX_F3     (1<<9)    // REP/SIMD前缀 (0xF3)
#define PFX_CS~SS  (1<<10~15) // 段前缀

// VEX 专用
#define PFX_VEX    (1<<16)   // VEX前缀存在标记
#define PFX_VEXL   (1<<17)   // L位：向量长度
#define PFX_VEXnV0 (1<<18)   // ~vvvv[0]
#define PFX_VEXnV1 (1<<19)   // ~vvvv[1]
#define PFX_VEXnV2 (1<<20)   // ~vvvv[2]
#define PFX_VEXnV3 (1<<21)   // ~vvvv[3]
```

**关键设计**：VEX 中的 R/X/B/W 位直接复用了 `PFX_REXR`、`PFX_REXX`、`PFX_REXB`、`PFX_REXW` 位。后续代码无需区分这些位来自 REX 还是 VEX，统一通过 `getRexR(pfx)` 等函数访问。

---

### 五、VEX前缀中 **~vvvv** 的特殊含义

vvvv 字段以 **取反(one's complement)** 形式存储，Valgrind 中通过 `getVexNvvvv()` 函数取回原始值（guest_amd64_toIR.c）：

```c
static UInt getVexNvvvv ( Prefix pfx ) {
    UInt r = (UInt)pfx;
    r /= (UInt)PFX_VEXnV0;  // 右移18位
    return r & 0xF;           // 取低4位
}
```

**用途**：vvvv 编码的是 **第二个源操作数** 或 **目标操作数** 的寄存器号。例如在三操作数指令中：

```asm
VADDPS  xmm1, xmm2, xmm3    ; xmm1 = xmm2 + xmm3
         ↑      ↑      ↑
       ModRM.g  vvvv  ModRM.rm
```

- `xmm1` → 由 ModR/M 的 reg 字段 + REX.R 编码
- `xmm2` → 由 VEX.vvvv 编码
- `xmm3` → 由 ModR/M 的 r/m 字段 + REX.B 编码

**重要规则**：如果指令 **不使用** vvvv 字段，该字段 **必须为 0b1111**（取反后为 0）。Valgrind 在解码后会检查（guest_amd64_toIR.c）：

```c
if (!uses_vvvv) {
    if (getVexNvvvv(pfx) != 0)
        goto decode_failure;
}
```

---

### 六、 VEX.L 向量长度位

通过 `getVexL()` 获取（guest_amd64_toIR.c）：

```c
static Int getVexL ( Prefix pfx ) {
    return (pfx & PFX_VEXL) ? 1 : 0;
}
```

| L值 | 向量宽度 | 寄存器 |
|-----|---------|--------|
| 0 | 128 位 | XMM0-XMM15 |
| 1 | 256 位 | YMM0-YMM15 |

**关键行为差异**：
- `VEX.128` 编码的指令执行后，**自动清零** YMM 寄存器的高 128 位（bit 255:128）
- Legacy SSE 指令（无 VEX）**保留** YMM 的高 128 位不变

---

### 七、Escape 序列与 Opcode 分发

解码出 VEX 前缀后，根据 `Escape` + 是否有 `PFX_VEX` 分发到不同的解码函数（guest_amd64_toIR.c）：

```
有VEX时:
  ESC_0F   → dis_ESC_0F__VEX()      // VADDPS, VMOVUPS 等
  ESC_0F38 → dis_ESC_0F38__VEX()    // VPERMD, VPSHUFB 等  
  ESC_0F3A → dis_ESC_0F3A__VEX()    // VPERM2F128, VBLENDPS 等
  ESC_NONE → decode_failure          // VEX 必须有 escape

无VEX时(Legacy):
  ESC_NONE → dis_ESC_NONE()         // ADD, MOV 等普通指令
  ESC_0F   → dis_ESC_0F()           // SSE指令等
  ESC_0F38 → dis_ESC_0F38()
  ESC_0F3A → dis_ESC_0F3A()
```

---

### 八、ModR/M 字节解码

ModR/M 紧跟在 opcode 之后，格式为（guest_amd64_toIR.c）：

```
[mod(2位)][reg/opcode(3位)][r/m(3位)]
 7    6    5    4    3    2    1    0
```

| 字段 | 含义 |
|------|------|
| **mod** | `11` = 寄存器直接寻址；其他 = 内存寻址 |
| **reg** (g字段) | 3位寄存器号，与 VEX.R 组合 → 4位 (0-15) |
| **r/m** (e字段) | 3位寄存器/内存基址，与 VEX.B 组合 → 4位 (0-15) |

关键辅助函数：
```c
epartIsReg(modrm)     // mod == 0b11 ?
gregLO3ofRM(modrm)    // 取 reg 字段低3位
eregLO3ofRM(modrm)    // 取 r/m 字段低3位
gregOfRexRM(pfx, modrm) // reg[3位] + REX.R → 完整4位寄存器号
eregOfRexRM(pfx, modrm) // r/m[3位] + REX.B → 完整4位寄存器号
```

---

### 九、完整解码示例

以 `VADDPS ymm1, ymm2, ymm3` 为例：

```
机器码: C5 EC 58 CB
```

解码过程：

1. **`0xC5`** → 二字节 VEX
2. **`0xEC = 1110_1100`**
   - R=1 → REX.R=0
   - ~v3=1, ~v2=1, ~v1=0, ~v0=1 → vvvv = ~(1101) = 0010 → **寄存器2 (ymm2)**
   - L=1 → **256位操作 (YMM)**
   - pp=00 → 无SIMD前缀
   - 隐含 escape = **ESC_0F**
3. **`0x58`** → opcode，在 ESC_0F 空间中 = **ADDPS**（pp=00，无前缀版本）
4. **`0xCB = 11_001_011`**
   - mod=11 → 寄存器直接寻址
   - reg=001, R=0 → 寄存器号 = **1 (ymm1)** = 目标
   - r/m=011, B=0 → 寄存器号 = **3 (ymm3)** = 源

**结果**：`VADDPS ymm1, ymm2, ymm3` → ymm1 = ymm2 + ymm3（256位单精度浮点加法）