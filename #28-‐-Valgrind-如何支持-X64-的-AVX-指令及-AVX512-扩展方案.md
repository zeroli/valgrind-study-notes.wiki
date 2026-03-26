# Valgrind 如何支持 X64 的 AVX 指令及 AVX512 扩展方案

## 一、AVX 支持架构概览

### 1.1 客户机状态表示

Valgrind 通过 **VexGuestAMD64State** 结构表示 AMD64 处理器状态，其中包含 AVX 寄存器：

```c
// VEX/pub/libvex_guest_amd64.h
typedef struct {
   // ... 通用寄存器 ...
   
   /* YMM寄存器 (256位 AVX寄存器) */
   /* 216 */ ULong guest_SSEROUND;  // SSE舍入模式
   /* 224 */ U256  guest_YMM0;      // YMM0-YMM15 (16个256位寄存器)
   U256  guest_YMM1;
   U256  guest_YMM2;
   // ... YMM3 到 YMM15 ...
   U256  guest_YMM16;  // 伪寄存器,用于中间计算
   
   // ... FPU/其他状态 ...
} VexGuestAMD64State;
```

**关键设计点:**
- **YMM寄存器包含XMM**: YMM[127:0] = XMM, YMM[255:128] = 高128位
- **U256类型**: 实际上是 `UInt[8]` 数组 (8 x 32位 = 256位)
- **连续分配**: YMM0-YMM15 连续布局,便于数组访问

### 1.2 VEX IR 类型支持

VEX IR 中定义了 V256 类型用于表示 AVX 向量:

```c
// VEX/pub/libvex_ir.h
typedef enum {
   Ity_V128,   // 128位向量 (SSE)
   Ity_V256,   // 256位向量 (AVX)
   // ... 其他类型 ...
} IRType;
```

**配套操作符 (400+ IROps):**
```c
// 256位 SIMD 整数运算
Iop_Add8x32, Iop_Add16x16, Iop_Add32x8, Iop_Add64x4
Iop_Sub8x32, Iop_Mul16x16, Iop_Mul32x8

// 256位 SIMD 浮点运算
Iop_Add32Fx8, Iop_Sub32Fx8, Iop_Mul32Fx8, Iop_Div32Fx8  // 8路单精度
Iop_Add64Fx4, Iop_Sub64Fx4, Iop_Mul64Fx4, Iop_Div64Fx4  // 4路双精度

// 256位向量操作
Iop_V256to64_0, Iop_V256to64_1, Iop_V256to64_2, Iop_V256to64_3  // 提取
Iop_64x4toV256                                                   // 组合
Iop_V256toV128_0, Iop_V256toV128_1                              // 分割
Iop_V128HLtoV256                                                 // 拼接
```

## 二、VEX 前缀解码机制

### 2.1 VEX 前缀标志

Valgrind 通过 **Prefix** 位掩码跟踪VEX信息:

```c
// VEX/priv/guest_amd64_toIR.c
typedef UInt Prefix;

#define PFX_VEX    (1<<16)   // VEX前缀存在 (0xC4 或 0xC5)
#define PFX_VEXL   (1<<17)   // VEX.L 位 (0=128位, 1=256位)
#define PFX_VEXnV0 (1<<18)   // ~VEX.vvvv[0] (取反的额外寄存器字段)
#define PFX_VEXnV1 (1<<19)   // ~VEX.vvvv[1]
#define PFX_VEXnV2 (1<<20)   // ~VEX.vvvv[2]
#define PFX_VEXnV3 (1<<21)   // ~VEX.vvvv[3]

// 提取VEX.vvvv字段 (已取反,恢复原值)
static UInt getVexNvvvv(Prefix pfx) {
   UInt r = (UInt)pfx;
   r /= (UInt)PFX_VEXnV0;  // 右移18位
   return r & 0xF;          // 提取4位
}

static UInt getVexL(Prefix pfx) {
   return (pfx & PFX_VEXL) ? 1 : 0;
}
```

### 2.2 VEX 前缀解码流程

```c
// VEX/priv/guest_amd64_toIR.c (主解码器循环)
switch (getUChar(delta)) {
   
   case 0xC4:  // 3字节 VEX 前缀
      {
         pfx = clearSegBits(pfx);
         UChar m_byte   = getUChar(delta+1);  // Map select
         UChar rxb_byte = getUChar(delta+2);  // 操作数信息
         
         // 提取 VEX 字段
         pfx |= PFX_VEX;
         if (m_byte & (1<<7)) pfx |= PFX_REXR;  // ~R
         if (m_byte & (1<<6)) pfx |= PFX_REXX;  // ~X
         if (m_byte & (1<<5)) pfx |= PFX_REXB;  // ~B
         
         // VEX.vvvv (4位额外寄存器,取反存储)
         UInt vvvv = (rxb_byte >> 3) & 0xF;
         pfx |= (((~vvvv) & 0xF) << 18);  // 取反并编码到PFX_VEXnV*
         
         // VEX.W 位
         if (rxb_byte & (1<<7)) pfx |= PFX_REXW;
         
         // VEX.L 位 (向量长度)
         if (rxb_byte & (1<<2)) pfx |= PFX_VEXL;
         
         // VEX.pp (前缀编码)
         switch (rxb_byte & 3) {
            case 0: break;             // 无前缀
            case 1: pfx |= PFX_66; break;  // 0x66
            case 2: pfx |= PFX_F3; break;  // 0xF3
            case 3: pfx |= PFX_F2; break;  // 0xF2
         }
         
         delta += 3;
         // 根据 map_select 分发到相应解码器
         switch (m_byte & 0x1F) {
            case 1:  goto decode_0F;      // 0F 指令
            case 2:  goto decode_0F38;    // 0F 38 指令
            case 3:  goto decode_0F3A;    // 0F 3A 指令
            default: goto decode_failure;
         }
      }
      
   case 0xC5:  // 2字节 VEX 前缀 (简化形式)
      {
         pfx = clearSegBits(pfx);
         UChar rxb_byte = getUChar(delta+1);
         
         pfx |= PFX_VEX;
         if (rxb_byte & (1<<7)) pfx |= PFX_REXR;  // ~R
         
         // VEX.vvvv
         UInt vvvv = (rxb_byte >> 3) & 0xF;
         pfx |= (((~vvvv) & 0xF) << 18);
         
         // VEX.L
         if (rxb_byte & (1<<2)) pfx |= PFX_VEXL;
         
         // VEX.pp
         switch (rxb_byte & 3) {
            case 0: break;
            case 1: pfx |= PFX_66; break;
            case 2: pfx |= PFX_F3; break;
            case 3: pfx |= PFX_F2; break;
         }
         
         delta += 2;
         goto decode_0F;  // 2字节VEX只能编码 0F map
      }
}
```

## 三、AVX 指令翻译实例

### 3.1 VADDPD (256位双精度浮点加法)

```c
// VEX/priv/guest_amd64_toIR.c
// VADDPD ymm1, ymm2, ymm3/m256 = VEX.NDS.256.66.0F.WIG 58 /r

Long dis_VEX_NDS_256_AnySimdPfx_0F_WIG(
   /*OUT*/ Bool* uses_vvvv,
   const VexAbiInfo* vbi,
   Prefix pfx, Long delta,
   const HChar* name,
   IROp op,
   Bool invertLeftArg,
   Bool swapArgs
) {
   UChar  modrm = getUChar(delta);
   UInt   rG    = gregOfRexRM(pfx, modrm);  // 目标寄存器
   UInt   rV    = getVexNvvvv(pfx);         // VEX.vvvv寄存器
   IRTemp sV    = newTemp(Ity_V256);        // 源操作数1
   IRTemp dV    = newTemp(Ity_V256);        // 源操作数2
   
   assign(sV, getYMMReg(rV));  // 读取VEX.vvvv指定的YMM寄存器
   
   if (epartIsReg(modrm)) {
      // 寄存器操作数
      UInt rE = eregOfRexRM(pfx, modrm);
      assign(dV, getYMMReg(rE));
      delta += 1;
      DIP("v%s %s,%s,%s\n", name,
          nameYMMReg(rE), nameYMMReg(rV), nameYMMReg(rG));
   } else {
      // 内存操作数
      IRTemp addr = disAMode(&alen, vbi, pfx, delta, dis_buf, 0);
      assign(dV, loadLE(Ity_V256, mkexpr(addr)));
      delta += alen;
      DIP("v%s %s,%s,%s\n", name,
          dis_buf, nameYMMReg(rV), nameYMMReg(rG));
   }
   
   // 生成IR操作
   IRExpr* res = binop(op, mkexpr(sV), mkexpr(dV));  // Iop_Add64Fx4
   putYMMReg(rG, res);  // 写入目标YMM寄存器
   
   *uses_vvvv = True;
   return delta;
}

// 在主解码循环中调用:
case 0x58:  // VADDPD
   if (have66noF2noF3(pfx) && 1==getVexL(pfx)) {
      delta = dis_VEX_NDS_256_AnySimdPfx_0F_WIG(
                 &uses_vvvv, vbi, pfx, delta,
                 "addpd", Iop_Add64Fx4,  // 4路双精度加法
                 False, False);
      goto decode_success;
   }
   break;
```

**生成的 IR 示例:**
```
// vaddpd %ymm1, %ymm2, %ymm0
t1 = GET:V256(YMM2_offset)        // 读取 YMM2
t2 = GET:V256(YMM1_offset)        // 读取 YMM1
t3 = Add64Fx4(t1, t2)             // 4路并行双精度加法
PUT(YMM0_offset) = t3             // 写入 YMM0
```

### 3.2 VBROADCASTSS (广播标量到向量)

```c
// VBROADCASTSS xmm2/m32, ymm1 = VEX.256.66.0F38.W0 18 /r

case 0x18:
   if (have66noF2noF3(pfx) && 1==getVexL(pfx)/*256*/) {
      UChar  modrm = getUChar(delta);
      UInt   rG    = gregOfRexRM(pfx, modrm);
      IRTemp s32   = newTemp(Ity_I32);
      
      if (epartIsReg(modrm)) {
         UInt rE = eregOfRexRM(pfx, modrm);
         assign(s32, getXMMRegLane32(rE, 0));  // 取XMM低32位
         delta += 1;
         DIP("vbroadcastss %s,%s\n", nameXMMReg(rE), nameYMMReg(rG));
      } else {
         addr = disAMode(&alen, vbi, pfx, delta, dis_buf, 0);
         assign(s32, loadLE(Ity_I32, mkexpr(addr)));  // 从内存加载32位
         delta += alen;
         DIP("vbroadcastss %s,%s\n", dis_buf, nameYMMReg(rG));
      }
      
      // 将32位复制到YMM寄存器的8个lane
      for (UInt i = 0; i < 8; i++) {
         putYMMRegLane32(rG, i, mkexpr(s32));
      }
      goto decode_success;
   }
   break;
```

### 3.3 VPERM2F128 (256位排列)

```c
// VPERM2F128 imm8, ymm3/m256, ymm2, ymm1 = VEX.NDS.256.66.0F3A.W0 06 /r ib

case 0x06:
   if (have66noF2noF3(pfx) && 1==getVexL(pfx) && 0==getRexW(pfx)) {
      UChar  modrm = getUChar(delta);
      UInt   imm8  = 0;
      UInt   rG    = gregOfRexRM(pfx, modrm);
      UInt   rV    = getVexNvvvv(pfx);
      
      // 将256位寄存器分解为2个128位块
      IRTemp s00 = newTemp(Ity_V128);  // ymm2 低128位
      IRTemp s01 = newTemp(Ity_V128);  // ymm2 高128位
      IRTemp s10 = newTemp(Ity_V128);  // ymm3 低128位
      IRTemp s11 = newTemp(Ity_V128);  // ymm3 高128位
      
      assign(s00, getYMMRegLane128(rV, 0));
      assign(s01, getYMMRegLane128(rV, 1));
      
      if (epartIsReg(modrm)) {
         UInt rE = eregOfRexRM(pfx, modrm);
         assign(s10, getYMMRegLane128(rE, 0));
         assign(s11, getYMMRegLane128(rE, 1));
         delta += 1;
         imm8 = getUChar(delta);
         DIP("vperm2f128 $%u,%s,%s,%s\n",
             imm8, nameYMMReg(rE), nameYMMReg(rV), nameYMMReg(rG));
      } else {
         addr = disAMode(&alen, vbi, pfx, delta, dis_buf, 1);
         assign(s10, loadLE(Ity_V128, mkexpr(addr)));
         assign(s11, loadLE(Ity_V128, binop(Iop_Add64, mkexpr(addr), mkU64(16))));
         delta += alen;
         imm8 = getUChar(delta);
         DIP("vperm2f128 $%u,%s,%s,%s\n",
             imm8, dis_buf, nameYMMReg(rV), nameYMMReg(rG));
      }
      delta++;
      
      // 根据imm8选择128位块
      #define SEL(_nn) (((_nn)==0) ? s00 : ((_nn)==1) ? s01 \
                                       : ((_nn)==2) ? s10 : s11)
      putYMMRegLane128(rG, 0, mkexpr(SEL((imm8 >> 0) & 3)));
      putYMMRegLane128(rG, 1, mkexpr(SEL((imm8 >> 4) & 3)));
      #undef SEL
      
      // 处理清零位
      if (imm8 & (1<<3)) putYMMRegLane128(rG, 0, mkV128(0));
      if (imm8 & (1<<7)) putYMMRegLane128(rG, 1, mkV128(0));
      
      *uses_vvvv = True;
      goto decode_success;
   }
   break;
```

## 四、辅助函数与工具

### 4.1 YMM 寄存器访问

```c
// VEX/priv/guest_amd64_toIR.c

// 读取完整256位YMM寄存器
static IRExpr* getYMMReg(UInt ymmreg) {
   vassert(ymmreg < 17);  // YMM0-YMM16
   return IRExpr_Get(ymmGuestRegOffset(ymmreg), Ity_V256);
}

// 写入完整256位YMM寄存器
static void putYMMReg(UInt ymmreg, IRExpr* e) {
   vassert(ymmreg < 17);
   vassert(typeOfIRExpr(irsb->tyenv, e) == Ity_V256);
   stmt(IRStmt_Put(ymmGuestRegOffset(ymmreg), e));
}

// 获取YMM寄存器的128位lane (0=低, 1=高)
static IRExpr* getYMMRegLane128(UInt ymmreg, UInt laneno) {
   vassert(ymmreg < 17 && laneno <= 1);
   return IRExpr_Get(ymmGuestRegOffset(ymmreg) + 16 * laneno, Ity_V128);
}

// 设置YMM寄存器的128位lane
static void putYMMRegLane128(UInt ymmreg, UInt laneno, IRExpr* e) {
   vassert(ymmreg < 17 && laneno <= 1);
   vassert(typeOfIRExpr(irsb->tyenv, e) == Ity_V128);
   stmt(IRStmt_Put(ymmGuestRegOffset(ymmreg) + 16 * laneno, e));
}

// 读取32位lane (0-7)
static IRExpr* getYMMRegLane32(UInt ymmreg, UInt laneno) {
   vassert(ymmreg < 17 && laneno <= 7);
   return IRExpr_Get(ymmGuestRegOffset(ymmreg) + 4 * laneno, Ity_I32);
}

// 写入32位lane
static void putYMMRegLane32(UInt ymmreg, UInt laneno, IRExpr* e) {
   vassert(ymmreg < 17 && laneno <= 7);
   vassert(typeOfIRExpr(irsb->tyenv, e) == Ity_I32);
   stmt(IRStmt_Put(ymmGuestRegOffset(ymmreg) + 4 * laneno, e));
}

// 写入低128位并清零高128位 (VEX编码要求)
static void putYMMRegLoAndZU(UInt ymmreg, IRExpr* e) {
   putYMMRegLane128(ymmreg, 0, e);
   putYMMRegLane128(ymmreg, 1, mkV128(0));
}
```

### 4.2 V256 向量分解/组合

```c
// 分解V256为4个64位部分
static void breakupV256to64s(IRTemp t256,
                              /*OUT*/IRTemp* t3, IRTemp* t2,
                              /*OUT*/IRTemp* t1, IRTemp* t0) {
   *t3 = newTemp(Ity_I64);
   *t2 = newTemp(Ity_I64);
   *t1 = newTemp(Ity_I64);
   *t0 = newTemp(Ity_I64);
   assign(*t3, unop(Iop_V256to64_3, mkexpr(t256)));
   assign(*t2, unop(Iop_V256to64_2, mkexpr(t256)));
   assign(*t1, unop(Iop_V256to64_1, mkexpr(t256)));
   assign(*t0, unop(Iop_V256to64_0, mkexpr(t256)));
}

// 分解V256为8个32位部分
static void breakupV256to32s(IRTemp t256,
                              /*OUT*/IRTemp* t7, IRTemp* t6,
                              /*OUT*/IRTemp* t5, IRTemp* t4,
                              /*OUT*/IRTemp* t3, IRTemp* t2,
                              /*OUT*/IRTemp* t1, IRTemp* t0) {
   IRTemp t128_1 = newTemp(Ity_V128);
   IRTemp t128_0 = newTemp(Ity_V128);
   assign(t128_1, unop(Iop_V256toV128_1, mkexpr(t256)));
   assign(t128_0, unop(Iop_V256toV128_0, mkexpr(t256)));
   breakupV128to32s(t128_1, t7, t6, t5, t4);
   breakupV128to32s(t128_0, t3, t2, t1, t0);
}

// 分解V256为2个V128
static void breakupV256toV128s(IRTemp t256,
                                /*OUT*/IRTemp* t1, IRTemp* t0) {
   *t1 = newTemp(Ity_V128);
   *t0 = newTemp(Ity_V128);
   assign(*t1, unop(Iop_V256toV128_1, mkexpr(t256)));
   assign(*t0, unop(Iop_V256toV128_0, mkexpr(t256)));
}
```

## 五、AVX512 支持扩展方案

要在 Valgrind 中添加 AVX-512 支持,需要进行以下系统性修改:

### 5.1 第一步: 扩展类型系统

#### 修改 libvex_ir.h

```c
typedef enum {
   // ... 现有类型 ...
   Ity_V256,   // 256位向量 (AVX)
   Ity_V512,   // 512位向量 (AVX-512) - 新增
   // ...
} IRType;

// 新增常量类型
typedef struct {
   IRConstTag tag;
   union {
      // ... 现有类型 ...
      ULong  V512;  // 64位句柄,指向512位常量表
   } Ico;
} IRConst;
```

#### 添加 U512 类型定义

```c
// VEX/pub/libvex_basictypes.h
typedef struct {
   UInt w32[16];  // 16 x 32位 = 512位
} U512;
```

### 5.2 第二步: 扩展客户机状态

#### 修改 libvex_guest_amd64.h

```c
typedef struct {
   // ... 现有字段 ...
   
   /* ZMM寄存器 (512位 AVX-512寄存器) */
   U512  guest_ZMM0;   // ZMM0-ZMM31 (32个512位寄存器)
   U512  guest_ZMM1;
   // ... ZMM2 到 ZMM31 ...
   
   /* AVX-512 opmask 寄存器 */
   ULong guest_K0;     // K0-K7 (8个64位掩码寄存器)
   ULong guest_K1;
   // ... K2 到 K7 ...
   
   // ... 其余字段 ...
} VexGuestAMD64State;
```

**注意事项:**
- ZMM[255:0] 包含 YMM
- YMM[127:0] 包含 XMM
- 需要32个ZMM寄存器(而非YMM的16个)
- K0 不能作为写掩码(硬编码为全1)

### 5.3 第三步: 添加 V512 IR 操作符

#### 修改 libvex_ir.h

```c
typedef enum {
   // ... 现有操作符 ...
   
   /* ------------------ 512位 SIMD 整数 ------------------ */
   // 拆包/打包
   Iop_V512to64_0,  // V512 -> I64 (提取lane 0-7)
   Iop_V512to64_1,
   // ... 到 Iop_V512to64_7 ...
   Iop_64x8toV512,  // (I64, I64, ..., I64) -> V512
   
   Iop_V512toV256_0, // V512 -> V256 (低256位)
   Iop_V512toV256_1, // V512 -> V256 (高256位)
   Iop_V256HLtoV512, // (V256, V256) -> V512
   
   // 算术运算
   Iop_Add8x64,  Iop_Add16x32, Iop_Add32x16, Iop_Add64x8,
   Iop_Sub8x64,  Iop_Sub16x32, Iop_Sub32x16, Iop_Sub64x8,
   Iop_Mul16x32, Iop_Mul32x16,
   
   /* ------------------ 512位 SIMD 浮点 ------------------ */
   // 单精度 (16路)
   Iop_Add32Fx16, Iop_Sub32Fx16, Iop_Mul32Fx16, Iop_Div32Fx16,
   Iop_Sqrt32Fx16,
   
   // 双精度 (8路)
   Iop_Add64Fx8, Iop_Sub64Fx8, Iop_Mul64Fx8, Iop_Div64Fx8,
   Iop_Sqrt64Fx8,
   
   /* ------------------ AVX-512 特有操作 ------------------ */
   // 掩码操作 (使用 Ity_I64 表示 64位掩码)
   Iop_MaskExpand8x64,   // 将8位掩码扩展到64位
   Iop_MaskExpand16x32,  // 将16位掩码扩展到32位
   
   // 融合乘加 (FMA)
   Iop_MAddF32x16, Iop_MAddF64x8,
   
   // 压缩/扩展
   Iop_Compress32x16, Iop_Expand32x16,
   Iop_Compress64x8,  Iop_Expand64x8,
   
   // ...
} IROp;
```

### 5.4 第四步: 扩展 VEX 前缀解码

#### 修改 guest_amd64_toIR.c

```c
// 添加 EVEX 前缀标志
#define PFX_EVEX    (1<<22)   // EVEX前缀存在 (0x62)
#define PFX_EVEXL   (1<<23)   // EVEX.L' 位
#define PFX_EVEXL2  (1<<24)   // EVEX.L (与 L' 组合决定向量长度)
#define PFX_EVEXaaa (0x7<<25) // EVEX.aaa (3位掩码寄存器选择)
#define PFX_EVEXz   (1<<28)   // EVEX.z (零掩码标志)
#define PFX_EVEXb   (1<<29)   // EVEX.b (广播/舍入控制)

// 获取向量长度 (0=128, 1=256, 2=512)
static UInt getEvexVL(Prefix pfx) {
   UInt L  = (pfx & PFX_EVEXL)  ? 1 : 0;
   UInt L2 = (pfx & PFX_EVEXL2) ? 1 : 0;
   return (L2 << 1) | L;
}

// 获取掩码寄存器编号 (0-7)
static UInt getEvexMask(Prefix pfx) {
   return (pfx >> 25) & 0x7;
}

// EVEX 前缀解码
case 0x62:  // 4字节 EVEX 前缀
   {
      UChar P0 = getUChar(delta+1);  // Map select + R/X/B
      UChar P1 = getUChar(delta+2);  // W + vvvv + 1 + pp
      UChar P2 = getUChar(delta+3);  // z + L'L + b + V' + aaa
      
      pfx = clearSegBits(pfx);
      pfx |= PFX_EVEX;
      
      // 提取字段 (详细略,类似VEX但更复杂)
      // ... 设置 PFX_REXR, PFX_REXX, PFX_REXB, PFX_REXW ...
      // ... 设置 PFX_VEXnV* ...
      // ... 设置 PFX_EVEXL, PFX_EVEXL2, PFX_EVEXaaa, PFX_EVEXz, PFX_EVEXb ...
      
      delta += 4;
      // 分发到 EVEX 解码器
      switch (P0 & 0x3) {
         case 1:  goto decode_0F_evex;
         case 2:  goto decode_0F38_evex;
         case 3:  goto decode_0F3A_evex;
         default: goto decode_failure;
      }
   }
```

### 5.5 第五步: 实现 AVX-512 指令解码器

#### 示例: VADDPS (512位,带掩码)

```c
// VADDPS zmm1{k1}{z}, zmm2, zmm3/m512/m32bcst
// = EVEX.NDS.512.0F.W0 58 /r

Long dis_EVEX_NDS_512_0F_W0(
   /*OUT*/ Bool* uses_vvvv,
   const VexAbiInfo* vbi,
   Prefix pfx, Long delta,
   const HChar* name,
   IROp op
) {
   UChar  modrm   = getUChar(delta);
   UInt   rG      = gregOfRexRM(pfx, modrm);    // 目标ZMM
   UInt   rV      = getVexNvvvv(pfx);           // 源ZMM1
   UInt   maskReg = getEvexMask(pfx);           // 掩码寄存器K0-K7
   Bool   zeroMask= (pfx & PFX_EVEXz) != 0;     // 零掩码标志
   Bool   broadcast=(pfx & PFX_EVEXb) != 0;     // 广播标志
   
   IRTemp sV   = newTemp(Ity_V512);
   IRTemp dV   = newTemp(Ity_V512);
   IRTemp mask = newTemp(Ity_I64);  // AVX-512掩码最多64位
   
   assign(sV, getZMMReg(rV));
   
   if (maskReg > 0) {  // K0 表示无掩码
      assign(mask, getKReg(maskReg));
   } else {
      assign(mask, mkU64(0xFFFFFFFFFFFFFFFFULL));  // 全1掩码
   }
   
   if (epartIsReg(modrm)) {
      UInt rE = eregOfRexRM(pfx, modrm);
      assign(dV, getZMMReg(rE));
      delta += 1;
      DIP("v%s {k%d}%s,%s,%s,%s\n", name, maskReg,
          zeroMask ? "{z}" : "",
          nameZMMReg(rE), nameZMMReg(rV), nameZMMReg(rG));
   } else {
      IRTemp addr = disAMode(&alen, vbi, pfx, delta, dis_buf, 0);
      
      if (broadcast) {
         // m32bcst: 从内存加载32位并广播到16个lane
         IRTemp scalar = newTemp(Ity_F32);
         assign(scalar, loadLE(Ity_F32, mkexpr(addr)));
         // 复制16次构造V512
         for (UInt i = 0; i < 16; i++) {
            putZMMRegLane32F(rG, i, mkexpr(scalar));
         }
         assign(dV, getZMMReg(rG));  // 读回构造的向量
      } else {
         // m512: 从内存加载512位
         assign(dV, loadLE(Ity_V512, mkexpr(addr)));
      }
      
      delta += alen;
      DIP("v%s {k%d}%s,%s,%s,%s\n", name, maskReg,
          zeroMask ? "{z}" : "",
          dis_buf, nameZMMReg(rV), nameZMMReg(rG));
   }
   
   // 执行掩码操作
   IRTemp result = newTemp(Ity_V512);
   assign(result, binop(op, mkexpr(sV), mkexpr(dV)));  // Iop_Add32Fx16
   
   // 应用掩码
   IRTemp masked = applyMask512_32(result, mask, zeroMask, rG);
   putZMMReg(rG, mkexpr(masked));
   
   *uses_vvvv = True;
   return delta;
}

// 辅助函数: 应用32位lane掩码
static IRTemp applyMask512_32(
   IRTemp src,      // 源V512
   IRTemp mask64,   // 64位掩码(但只用低16位)
   Bool   zeroMask, // 零掩码 vs 合并掩码
   UInt   dstReg    // 目标寄存器(合并掩码时需要)
) {
   IRTemp result = newTemp(Ity_V512);
   IRTemp lanes[16];
   
   // 分解源向量
   for (UInt i = 0; i < 16; i++) {
      lanes[i] = newTemp(Ity_I32);
      assign(lanes[i], getZMMRegLane32(dstReg, i));  // 先读现有值
   }
   
   // 应用掩码到每个lane
   for (UInt i = 0; i < 16; i++) {
      IRTemp srcLane = newTemp(Ity_I32);
      IRTemp maskBit = newTemp(Ity_I1);
      IRTemp selected = newTemp(Ity_I32);
      
      // 提取源lane
      assign(srcLane, /* 从src的第i个lane提取32位 */);
      
      // 提取掩码位
      assign(maskBit, binop(Iop_CmpNE32,
                            binop(Iop_And32,
                                  unop(Iop_64to32, mkexpr(mask64)),
                                  mkU32(1 << i)),
                            mkU32(0)));
      
      // 选择: 掩码=1 ? 新值 : (零掩码 ? 0 : 旧值)
      if (zeroMask) {
         assign(selected, IRExpr_ITE(mkexpr(maskBit),
                                     mkexpr(srcLane),
                                     mkU32(0)));
      } else {
         assign(selected, IRExpr_ITE(mkexpr(maskBit),
                                     mkexpr(srcLane),
                                     mkexpr(lanes[i])));
      }
      
      assign(lanes[i], mkexpr(selected));
   }
   
   // 重组V512
   // ... 使用 Iop_Qop(...) 组合16个32位值为V512 ...
   
   return result;
}
```

### 5.6 第六步: 添加寄存器访问函数

```c
// ZMM 寄存器访问
static IRExpr* getZMMReg(UInt zmmreg) {
   vassert(zmmreg < 32);
   return IRExpr_Get(zmmGuestRegOffset(zmmreg), Ity_V512);
}

static void putZMMReg(UInt zmmreg, IRExpr* e) {
   vassert(zmmreg < 32);
   vassert(typeOfIRExpr(irsb->tyenv, e) == Ity_V512);
   stmt(IRStmt_Put(zmmGuestRegOffset(zmmreg), e));
}

// K 掩码寄存器访问
static IRExpr* getKReg(UInt kreg) {
   vassert(kreg < 8);
   return IRExpr_Get(kGuestRegOffset(kreg), Ity_I64);
}

static void putKReg(UInt kreg, IRExpr* e) {
   vassert(kreg < 8);
   vassert(typeOfIRExpr(irsb->tyenv, e) == Ity_I64);
   stmt(IRStmt_Put(kGuestRegOffset(kreg), e));
}

// 32位浮点lane访问
static IRExpr* getZMMRegLane32F(UInt zmmreg, UInt laneno) {
   vassert(zmmreg < 32 && laneno < 16);
   return IRExpr_Get(zmmGuestRegOffset(zmmreg) + 4 * laneno, Ity_F32);
}

static void putZMMRegLane32F(UInt zmmreg, UInt laneno, IRExpr* e) {
   vassert(zmmreg < 32 && laneno < 16);
   vassert(typeOfIRExpr(irsb->tyenv, e) == Ity_F32);
   stmt(IRStmt_Put(zmmGuestRegOffset(zmmreg) + 4 * laneno, e));
}
```

### 5.7 第七步: 实现主机代码生成

#### 修改 host_amd64_isel.c

```c
static HReg iselVecExpr_wrk(ISelEnv* env, IRExpr* e) {
   switch (e->tag) {
      // ... 现有V128, V256处理 ...
      
      case Iex_Get: {
         if (e->Iex.Get.ty == Ity_V512) {
            // 分配512位主机寄存器 (ZMM0-ZMM31)
            HReg dst = newVRegV(env);
            AMD64AMode* am = AMD64AMode_IR(e->Iex.Get.offset,
                                           hregAMD64_RBP());
            addInstr(env, AMD64Instr_AvxLdSt(
                              True/*load*/, 64/*512位*/,
                              dst, am));
            return dst;
         }
         break;
      }
      
      case Iex_Binop: {
         if (e->Iex.Binop.op == Iop_Add32Fx16) {
            HReg argL = iselVecExpr(env, e->Iex.Binop.arg1);
            HReg argR = iselVecExpr(env, e->Iex.Binop.arg2);
            HReg dst  = newVRegV(env);
            // 生成 VADDPS zmm, zmm, zmm 指令
            addInstr(env, AMD64Instr_Sse64Fx16(
                              Asse_ADDPS, dst, argL, argR));
            return dst;
         }
         // ... 其他512位操作 ...
      }
      
      // ...
   }
}

// Put 处理
case Ist_Put:
   if (typeOfIRExpr(env->type_env, stmt->Ist.Put.data) == Ity_V512) {
      HReg src = iselVecExpr(env, stmt->Ist.Put.data);
      AMD64AMode* am = AMD64AMode_IR(stmt->Ist.Put.offset,
                                      hregAMD64_RBP());
      addInstr(env, AMD64Instr_AvxLdSt(
                        False/*store*/, 64/*512位*/,
                        src, am));
      return;
   }
   break;
```

### 5.8 第八步: 添加完整指令集

需要实现的主要AVX-512指令类别:

```c
/* AVX-512 Foundation (F) */
- VADDPS/PD, VSUBPS/PD, VMULPS/PD, VDIVPS/PD (512位,带掩码)
- VBROADCAST{SS,SD,I32x4,I64x2,F32x4,F64x2}
- VCOMPRESS/VEXPAND
- VCVT* (各种转换指令)
- VPERMT2*, VPERMI2* (排列指令)
- VPABS*, VPADD*, VPSUB*, VPMUL* (整数运算)
- VPAND/OR/XOR (逻辑运算)
- VPSLL/RL/RA (移位)
- VPTEST*, VPCMP* (比较)
- VMOV* (移动)
- VGATHER/VSCATTER (聚集/散布)

/* AVX-512 CD (Conflict Detection) */
- VPCONFLICT{D,Q}
- VPLZCNT{D,Q}

/* AVX-512 ER (Exponential and Reciprocal) */
- VEXP2PS/PD
- VRCP28PS/PD/SS/SD
- VRSQRT28PS/PD/SS/SD

/* AVX-512 PF (Prefetch) */
- VGATHERPF*
- VSCATTERPF*

/* AVX-512 BW (Byte and Word) */
- 8/16位操作的掩码版本
- VPMOV{S,Z,US}*{B,W}
- VPABS{B,W}

/* AVX-512 DQ (Doubleword and Quadword) */
- VPMULUDQ, VPMULDQ
- VFPCLASS*, VGETMANT*
- VRANGE*, VREDUCE*

/* AVX-512 VL (Vector Length) */
- 128/256位的AVX-512指令版本
```

## 六、实现建议与注意事项

### 6.1 渐进式实现

1. **阶段1: 基础设施**
   - 添加 V512 类型和基础操作符
   - 扩展客户机状态 (ZMM, K寄存器)
   - 实现 EVEX 前缀解码框架

2. **阶段2: 核心指令**
   - 实现无掩码的基础算术指令
   - 加载/存储指令
   - 数据移动指令

3. **阶段3: 掩码操作**
   - 实现掩码寄存器操作
   - 添加掩码合并/零化逻辑
   - 掩码算术指令

4. **阶段4: 高级特性**
   - 嵌入式广播
   - 舍入控制
   - 聚集/散布指令
   - 压缩/扩展指令

5. **阶段5: 扩展指令集**
   - AVX-512 CD/ER/PF
   - AVX-512 BW/DQ/VL

### 6.2 性能优化

```c
// 使用模板函数减少代码重复
#define DEFINE_AVX512_BINOP(NAME, OP) \
Long dis_##NAME##_evex( \
   /*OUT*/ Bool* uses_vvvv, \
   const VexAbiInfo* vbi, \
   Prefix pfx, Long delta \
) { \
   return dis_EVEX_NDS_512_0F_W0( \
      uses_vvvv, vbi, pfx, delta, \
      #NAME, Iop_##OP \
   ); \
}

DEFINE_AVX512_BINOP(addps, Add32Fx16)
DEFINE_AVX512_BINOP(subps, Sub32Fx16)
DEFINE_AVX512_BINOP(mulps, Mul32Fx16)
// ...
```

### 6.3 测试策略

```c
// 1. 单元测试 (检查IR生成)
void test_vaddps_512(void) {
   // 模拟指令: vaddps %zmm1, %zmm2, %zmm0
   UChar insn[] = {0x62, 0xF1, 0x6C, 0x48, 0x58, 0xC1};
   IRSB* irsb = disInstr_AMD64(...);
   
   // 验证生成的IR
   assert_has_get(irsb, "ZMM1");
   assert_has_get(irsb, "ZMM2");
   assert_has_binop(irsb, Iop_Add32Fx16);
   assert_has_put(irsb, "ZMM0");
}

// 2. 集成测试 (与真实CPU对比)
void test_avx512_correctness(void) {
   // 在支持AVX-512的硬件上运行
   // 比较Valgrind执行结果与原生执行结果
}

// 3. Memcheck 集成测试
void test_avx512_memcheck(void) {
   // 确保Memcheck正确跟踪V512值的定义性
}
```

### 6.4 调试建议

```c
// 添加详细的反汇编输出
if (vex_traceflags & VEX_TRACE_ASM) {
   vex_printf("  EVEX.512.66.0F.W0 58 /r\n");
   vex_printf("  vaddps {k%d}%s, %%zmm%d, %%zmm%d, %%zmm%d\n",
              maskReg, zeroMask ? "{z}" : "",
              rE, rV, rG);
   vex_printf("  Broadcast: %s\n", broadcast ? "yes" : "no");
}

// IR打印
if (vex_traceflags & VEX_TRACE_IR) {
   ppIRSB(irsb);
}
```

## 七、工作量估算

- **类型系统扩展**: 1-2周
- **客户机状态修改**: 1周
- **EVEX解码器**: 2-3周
- **基础指令实现**: 4-6周
- **掩码逻辑**: 2-3周
- **主机代码生成**: 3-4周
- **测试与调试**: 4-6周
- **文档编写**: 1-2周

**总计: 约3-6个月全职工作**

## 八、总结

Valgrind 对 AVX 的支持展示了其模块化和可扩展的架构设计:

1. **分层抽象**: 客户机状态 → VEX IR → 主机代码
2. **类型安全**: 强类型系统确保正确性
3. **工具化友好**: 通过IR插桩实现各种工具

扩展到 AVX-512 主要涉及:
- 添加512位类型和操作符
- 扩展寄存器状态 (ZMM, K寄存器)
- 实现EVEX前缀解码
- 处理掩码操作语义
- 实现200+条新指令

这是一个系统性工程,需要对x86-64架构、VEX IR和Valgrind内部机制有深入理解。