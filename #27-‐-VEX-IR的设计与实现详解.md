# VEX IR 设计与实现详解

## 一、VEX IR 设计哲学

### 1.1 核心设计理念

VEX IR (Valgrind Execution IR) 是一个**架构中立的中间表示**,其设计遵循以下核心原则:

1. **严格的 SSA (Static Single Assignment) 形式**
   - 每个临时变量只被赋值一次
   - 类型检查器强制执行这一规则
   - 简化数据流分析和优化

2. **完全扁平化的表达式**
   - 在插桩时,所有子表达式都是原子操作
   - 例子: `addl %eax, %ebx` 被翻译为:
     ```
     t1 = GET:I32(0)      // 读取 eax
     t2 = GET:I32(12)     // 读取 ebx  
     t3 = Add32(t1, t2)   // 执行加法
     PUT(0) = t3          // 写回 ebx
     PUT(60) = 0x00123456 // 更新 RIP
     ```

3. **明确的类型系统**
   - 15种基础类型: `Ity_I1, I8, I16, I32, I64, I128, F16, F32, F64, F128, V128, V256`
   - 每个操作都有明确的类型签名
   - 支持类型检查以保证正确性

4. **架构抽象**
   - 客户机指令 → VEX IR → 主机指令
   - 相同的IR可以在不同架构间翻译
   - 工具只需处理IR,不关心底层架构

## 二、类型系统详解

### 2.1 IRType 枚举

```c
typedef enum {
   Ity_INVALID = 0x1100,
   // 整数类型 (1-128位)
   Ity_I1,                    // 布尔/条件位
   Ity_I8,  Ity_I16, Ity_I32, Ity_I64, Ity_I128,
   
   // 浮点类型
   Ity_F16,                   // 半精度 (IEEE 754)
   Ity_F32,                   // 单精度
   Ity_F64,                   // 双精度
   Ity_F128,                  // 四精度
   
   // 十进制浮点 (DFP)
   Ity_D32, Ity_D64, Ity_D128,
   
   // SIMD 向量类型
   Ity_V128,                  // 128位向量 (SSE/NEON)
   Ity_V256                   // 256位向量 (AVX)
} IRType;
```

**设计要点:**
- 类型大小明确,避免歧义
- 支持现代SIMD指令集
- 十进制浮点支持IBM Power架构

### 2.2 IRConst - 常量表示

```c
typedef struct {
   IRConstTag tag;  // 标签指示类型
   union {
      Bool   I1;
      UChar  U8;
      UShort U16;
      UInt   U32;
      ULong  U64;
      Float  F32;    // IEEE 754单精度
      Double F64;    // IEEE 754双精度
      UShort V128;   // 16位句柄,指向128位值
      UInt   V256;   // 32位句柄,指向256位值
   } Ico;
} IRConst;
```

**V128/V256特殊处理:**
- 大常量不直接嵌入IR
- 使用句柄引用,存储在单独表中
- 允许参与CSE(公共子表达式消除)

## 三、操作符系统 (IROp)

### 3.1 操作符分类

VEX定义了**400+**个原语操作,按功能分类:

#### 整数运算
```c
// 算术运算 (8/16/32/64/128位变体)
Iop_Add8, Iop_Add16, Iop_Add32, Iop_Add64
Iop_Sub8, Iop_Sub16, Iop_Sub32, Iop_Sub64
Iop_Mul8, Iop_Mul16, Iop_Mul32, Iop_Mul64

// 带进位的扩展乘法
Iop_MullS8, Iop_MullS16, Iop_MullS32, Iop_MullS64  // 有符号
Iop_MullU8, Iop_MullU16, Iop_MullU32, Iop_MullU64  // 无符号

// 除法 (多种变体)
Iop_DivU32, Iop_DivS32   // 简单除法
Iop_DivModS64to32        // 同时返回商和余数
```

#### 位操作
```c
Iop_And8...Iop_And64
Iop_Or8...Iop_Or64
Iop_Xor8...Iop_Xor64
Iop_Shl8...Iop_Shl64     // 逻辑左移
Iop_Shr8...Iop_Shr64     // 逻辑右移
Iop_Sar8...Iop_Sar64     // 算术右移

// 位计数
Iop_Clz32, Iop_Clz64     // 前导零
Iop_Ctz32, Iop_Ctz64     // 尾随零
Iop_PopCount32, Iop_PopCount64  // 1的个数
```

#### 浮点运算
```c
// 二元运算 (带舍入模式)
Iop_AddF64, Iop_SubF64, Iop_MulF64, Iop_DivF64
Iop_AddF32, Iop_SubF32, Iop_MulF32, Iop_DivF32

// 融合乘加 (FMA)
Iop_MAddF64  // (arg2 * arg3) + arg4
Iop_MSubF64  // (arg2 * arg3) - arg4

// 数学函数
Iop_SqrtF64, Iop_SqrtF32
Iop_SinF64, Iop_CosF64, Iop_TanF64  // x86特定
```

#### SIMD操作
```c
// 128位SIMD整数
Iop_Add8x16, Iop_Add16x8, Iop_Add32x4, Iop_Add64x2
Iop_Mul16x8, Iop_Mul32x4
Iop_QAdd8Sx16  // 饱和加法

// 128位SIMD浮点
Iop_Add32Fx4, Iop_Mul32Fx4  // 4路单精度
Iop_Add64Fx2, Iop_Mul64Fx2  // 2路双精度

// 打包/解包
Iop_InterleaveHI8x16, Iop_InterleaveLO8x16
Iop_NarrowBin16to8x16
```

### 3.2 类型签名函数

```c
void typeOfPrimop(IROp op,
   /*OUT*/ IRType* t_dst,   // 结果类型
   IRType* t_arg1,           // 第1参数类型
   IRType* t_arg2,           // 第2参数类型  
   IRType* t_arg3,           // 第3参数类型
   IRType* t_arg4            // 第4参数类型
);
```

**示例:**
- `Iop_Add32`: `(I32, I32) -> I32`
- `Iop_AddF64`: `(I32, F64, F64) -> F64` (第一个参数是舍入模式)
- `Iop_64HLtoV128`: `(I64, I64) -> V128`

## 四、表达式系统 (IRExpr)

### 4.1 表达式类型

```c
typedef enum {
   Iex_Binder,    // 模式匹配占位符(内部使用)
   Iex_Get,       // 读取客户机寄存器
   Iex_GetI,      // 索引读取(循环寄存器堆)
   Iex_RdTmp,     // 读取临时变量
   Iex_Qop,       // 四元操作
   Iex_Triop,     // 三元操作
   Iex_Binop,     // 二元操作
   Iex_Unop,      // 一元操作
   Iex_Load,      // 内存加载
   Iex_Const,     // 常量
   Iex_ITE,       // If-Then-Else
   Iex_CCall      // 调用C辅助函数
} IRExprTag;
```

### 4.2 关键表达式详解

#### Get - 读取客户机状态
```c
struct {
   Int    offset;  // 客户机状态偏移量
   IRType ty;      // 读取类型
} Get;
```
示例: `GET:I64(16)` - 读取偏移16处的64位值(可能是RAX)

#### GetI - 索引读取
```c
struct {
   IRRegArray* descr;  // 数组描述符
   IRExpr*     ix;     // 索引表达式
   Int         bias;   // 偏移调整
} GetI;
```
用途: x87 FP栈、ARM旋转寄存器
示例: `GETI(96:8xF64)[t5,-7]` - 循环访问8个F64寄存器

#### Binop - 二元操作
```c
struct {
   IROp    op;    // 操作符
   IRExpr* arg1;  // 参数1
   IRExpr* arg2;  // 参数2
} Binop;
```

#### Load - 内存加载
```c
struct {
   IREndness end;  // 字节序
   IRType    ty;   // 加载类型
   IRExpr*   addr; // 地址表达式
} Load;
```

#### ITE - 条件表达式
```c
struct {
   IRExpr* cond;   // 条件(必须是Ity_I1)
   IRExpr* iftrue; // 真分支
   IRExpr* iffalse;// 假分支
} ITE;
```

#### CCall - 辅助函数调用
```c
struct {
   IRCallee* cee;     // 被调用函数
   IRType    retty;   // 返回类型
   IRExpr**  args;    // 参数列表
} CCall;
```

## 五、语句系统 (IRStmt)

### 5.1 语句类型

```c
typedef enum {
   Ist_NoOp,      // 空操作
   Ist_IMark,     // 指令标记(META)
   Ist_AbiHint,   // ABI提示(META)
   Ist_Put,       // 写客户机寄存器
   Ist_PutI,      // 索引写入
   Ist_WrTmp,     // 写临时变量
   Ist_Store,     // 内存存储
   Ist_LoadG,     // 条件加载
   Ist_StoreG,    // 条件存储
   Ist_CAS,       // 原子比较交换
   Ist_LLSC,      // Load-Linked/Store-Conditional
   Ist_Dirty,     // 脏调用(副作用函数)
   Ist_MBE,       // 内存屏障
   Ist_Exit       // 块退出
} IRStmtTag;
```

### 5.2 核心语句详解

#### IMark - 指令标记
```c
struct {
   Addr  addr;   // 指令地址
   UInt  len;    // 指令长度
   UChar delta;  // 地址调整(Thumb=1, 其它=0)
} IMark;
```
**作用:** 标记原始机器指令边界,用于工具定位

#### Put - 写寄存器
```c
struct {
   Int     offset;  // 客户机状态偏移
   IRExpr* data;    // 写入数据
} Put;
```
示例: `PUT(16) = t5` - 将t5写入偏移16

#### WrTmp - 写临时变量
```c
struct {
   IRTemp  tmp;   // 目标临时变量
   IRExpr* data;  // 源表达式
} WrTmp;
```
**SSA规则:** 每个tmp只能被赋值一次

#### Store - 内存存储
```c
struct {
   IREndness end;   // 字节序
   IRExpr*   addr;  // 地址
   IRExpr*   data;  // 数据
} Store;
```

#### CAS - 原子操作
```c
typedef struct {
   IRTemp  oldHi, oldLo;  // 旧值接收者
   IREndness end;         // 字节序
   IRExpr* addr;          // 地址
   IRExpr* expdHi, expdLo;// 期望值
   IRExpr* dataHi, dataLo;// 新值
} IRCAS;
```
**支持:** 单元素和双元素CAS

#### Dirty - 副作用调用
```c
typedef struct {
   IRExpr*  guard;       // 条件执行
   IREffect effects;     // 副作用描述
   IRCallee* cee;        // 被调用函数
   IRExpr**  args;       // 参数
   IRTemp    tmp;        // 返回值(可选)
   ...
} IRDirty;
```

#### Exit - 块退出
```c
struct {
   IRExpr*  guard;      // 退出条件
   IRJumpKind jk;       // 跳转类型
   IRConst* dst;        // 目标地址
   Int      offsIP;     // IP寄存器偏移
} Exit;
```

## 六、IR超级块 (IRSB)

```c
typedef struct {
   IRTypeEnv*  tyenv;      // 类型环境
   IRStmt**    stmts;      // 语句数组
   Int         stmts_used; // 已用语句数
   IRExpr*     next;       // 下一块地址
   IRJumpKind  jumpkind;   // 跳转类型
   Int         offsIP;     // IP寄存器偏移
} IRSB;
```

**结构特点:**
- 单入口、单出口(可能有多个side-exit)
- 所有语句按顺序执行
- `next`字段指定下一个执行地址

## 七、翻译流程实例

### 7.1 x86-64 指令翻译示例

**源指令:** `addl %eax, %ebx`  
**客户机状态布局:**
- RAX @ offset 16
- RBX @ offset 32

**生成的IR:**
```
------ IMark(0x4000795, 2, 0) ------
t1 = GET:I32(16)        // rax低32位
t2 = GET:I32(32)        // rbx低32位
t3 = Add32(t1, t2)      // 32位加法
PUT(32) = t3            // 写回rbx
t4 = Xor32(t1, t2)      // 计算标志位辅助值
PUT(CC_OP) = 0x4        // 设置CC_OP为ADD
PUT(CC_DEP1) = t3       // 结果
PUT(CC_DEP2) = t4       // 辅助信息
PUT(RIP) = 0x4000797    // 更新指令指针
```

### 7.2 SIMD指令翻译

**源指令:** `paddd %xmm1, %xmm2`  
**IR翻译:**
```
t1 = GET:V128(offset_xmm1)
t2 = GET:V128(offset_xmm2)
t3 = Add32x4(t1, t2)           // 4路并行32位加法
PUT(offset_xmm2) = t3
```

## 八、IR优化机制

### 8.1 优化级别

源码中定义了三级优化(ir_opt.c):

**Level 0:**
- 仅扁平化为原子形式

**Level 1:**
- 扁平化
- 廉价变换:
  - 冗余Get消除
  - 冗余Put消除
  - 常量传播/折叠
  - 死代码消除
  - 辅助函数特化

**Level 2:**
- 包含Level 1
- 昂贵变换:
  - CSE(公共子表达式消除)
  - 加/减链折叠
  - 冗余GetI/PutI消除
- 循环展开

### 8.2 关键优化技术

#### 常量折叠
```c
// 优化前
t1 = Add32(0x5, 0x7)
t2 = Mul32(t1, 0x2)

// 优化后
t2 = 0x18
```

#### 冗余消除
```c
// 优化前  
PUT(16) = t1
t2 = GET:I32(16)

// 优化后
PUT(16) = t1
t2 = t1  // 直接使用t1
```

#### CSE
```c
// 优化前
t1 = Add32(t0, 0x4)
...
t5 = Add32(t0, 0x4)

// 优化后
t1 = Add32(t0, 0x4)
...
t5 = t1  // 重用计算结果
```

## 九、类型检查与验证

VEX提供严格的IR验证(`sanityCheckIRSB`):

1. **SSA检查:** 确保每个tmp只赋值一次
2. **类型一致性:** 验证操作符类型签名
3. **控制流合法性:** 检查跳转目标
4. **内存访问对齐**
5. **临时变量范围检查**

## 十、架构翻译实例

### 10.1 Guest到IR (以AMD64为例)

从guest_amd64_toIR.c中可见翻译器结构:

```c
// 翻译器全局状态
static const UChar* guest_code;       // 客户机代码指针
static Addr64 guest_RIP_curr_instr;   // 当前指令地址
static IRSB* irsb;                    // 目标IR块

// 辅助函数
static IRTemp newTemp(IRType ty);
static void stmt(IRStmt* st);
static void assign(IRTemp dst, IRExpr* e);
```

**翻译流程:**
1. 解码客户机指令
2. 根据操作码调用相应处理函数
3. 生成IR语句序列
4. 更新RIP

### 10.2 IR到Host代码生成

通过后端选择器(`host_*_isel.c`)将IR翻译为主机指令:

1. **指令选择:** IR操作 → 主机指令模式
2. **寄存器分配:** 临时变量 → 物理寄存器
3. **代码发射:** 生成机器码

## 十一、设计优势总结

1. **架构中立性**
   - 工具开发者只需理解IR
   - 新架构移植成本降低

2. **优化友好**
   - SSA形式简化数据流分析
   - 扁平化表达式便于模式匹配
   - 类型信息辅助优化决策

3. **可验证性**
   - 强类型系统
   - SSA约束
   - 完备的验证器

4. **工具化支持**
   - IMark提供指令边界
   - Dirty语句描述副作用
   - 精确异常支持(通过寄存器更新策略)

5. **现代ISA覆盖**
   - SIMD支持(SSE/AVX/NEON)
   - 原子操作(CAS/LLSC)
   - 浮点(包括十进制浮点)

这个IR设计充分平衡了**表达能力**、**优化空间**和**实现复杂度**,是动态二进制插桩领域的经典设计。