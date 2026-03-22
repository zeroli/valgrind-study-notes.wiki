# Valgrind/VEX完整的调试跟踪系统
## **方法一：通过Valgrind命令行参数**

运行Valgrind时使用 `--vex-iropt-verbosity` 和 `--trace-flags` 参数：

```bash
valgrind --vex-iropt-verbosity=2 \
         --trace-flags=11111111 \
         ./your_program
```

或者更详细的控制：

```bash
valgrind --vex-iropt-verbosity=2 \
         --vex-guest-max-insns=1 \
         --trace-flags=11111111 \
         --trace-notbelow=999999 \
         ./your_program
```

## **方法二：设置环境变量** 

Read [](file:///c%3A/open-project/valgrind-3.18-avx512patch/valgrind-3.18-avx512patch/VEX/priv/main_main.c#260-260), lines 260 to 330

Searched for text `VEX_TRACE`, 20 results

让我查看跟踪标志的定义： 

Searching for text `#define VEX_TRACE`

Read [](file:///c%3A/open-project/valgrind-3.18-avx512patch/valgrind-3.18-avx512patch/VEX/priv/main_globals.h)

完美！现在让我查看如何从Valgrind设置这些标志： 

Searched for text `traceflags` (`**/coregrind/m_translate.c`), 1 result

Searched for text `trace-flags`, 15 results

太好了！现在我有完整的信息了。让我给用户一个完整的答案：

## **启用Valgrind翻译过程的完整调试输出**

Valgrind/VEX提供了完整的跟踪标志系统来输出翻译的每个阶段。以下是详细方法：

### **跟踪标志说明**

根据 main_globals.h，每个bit控制一个阶段：

```c
#define VEX_TRACE_FE     (1 << 7)  /* 128 - 前端: 显示客户指令转换成IR */
#define VEX_TRACE_OPT1   (1 << 6)  /* 64  - 第一次IR优化后 */
#define VEX_TRACE_INST   (1 << 5)  /* 32  - 工具插桩后 */
#define VEX_TRACE_OPT2   (1 << 4)  /* 16  - 第二次IR优化后 */
#define VEX_TRACE_TREES  (1 << 3)  /* 8   - 树构建后 */
#define VEX_TRACE_VCODE  (1 << 2)  /* 4   - 指令选择(虚拟寄存器) */
#define VEX_TRACE_RCODE  (1 << 1)  /* 2   - 寄存器分配后 */
#define VEX_TRACE_ASM    (1 << 0)  /* 1   - 最终汇编输出 */
```

### **使用方法**

#### **方法1：显示所有阶段（推荐）**

```bash
valgrind --trace-flags=11111111 \
         --vex-iropt-verbosity=2 \
         --trace-notbelow=999999 \
         ./your_program
```

参数说明：
- `--trace-flags=11111111`：启用所有8个跟踪标志（二进制表示）
- `--vex-iropt-verbosity=2`：详细的IR优化信息
- `--trace-notbelow=999999`：不限制跟踪的块数（默认会停止）

#### **方法2：只看关键阶段**

```bash
# 只看：客户指令→IR、最终汇编
valgrind --trace-flags=10000001 ./your_program

# 只看：IR转换、指令选择、最终汇编  
valgrind --trace-flags=10000101 ./your_program

# 只看：IR、指令选择(虚拟寄存器)、寄存器分配、汇编
valgrind --trace-flags=10000111 ./your_program
```

#### **方法3：限制翻译块数量（避免输出过多）**

```bash
valgrind --trace-flags=11111111 \
         --vex-guest-max-insns=5 \
         --trace-notbelow=1 \
         --trace-notabove=10 \
         ./your_program
```

参数说明：
- `--vex-guest-max-insns=5`：每个翻译块最多包含5条客户指令
- `--trace-notbelow=1`：从第1个块开始跟踪
- `--trace-notabove=10`：只跟踪前10个块

### **输出示例**

使用 `--trace-flags=11111111` 后，你会看到类似这样的输出：

```
------------------------  Front end  ------------------------

disInstr(amd64): unhandled instruction bytes: 0x48 0x89 0xC3
   at 0x400500
GuestBytes 400500 3  48 89 c3

------ IMark(0x400500, 3, 0) ------
   t0 = GET:I64(guest_RAX)
   PUT(guest_RBX) = t0

------------------------  After pre-instr IR optimisation  ------------------------

   IMark(0x400500, 3, 0)
   t0 = GET:I64(guest_RAX)
   PUT(guest_RBX) = t0

------------------------  After instrumentation  ------------------------

   IMark(0x400500, 3, 0)
   t0 = GET:I64(guest_RAX)
   PUT(guest_RBX) = t0

------------------------  After tree-building  ------------------------

   IMark(0x400500, 3, 0)
   t0 = GET:I64(guest_RAX)
   PUT(guest_RBX) = t0

------------------------  Instruction selection  ------------------------

  0   v-MoveL %vR30, %vR10
  1   v-MoveL %vR10, %vR31

------------------------  Register-allocated code  ------------------------

  0   MoveL %r10, %rbx
  1   MoveL %rbx, %rcx

------------------------  Assembly  ------------------------

MoveL %r10, %rbx
4c 89 d3

MoveL %rbx, %rcx
48 89 d9
```

### **环境变量方式**

如果要在代码中或通过库接口控制，可以直接设置：

```c
// 在VEX初始化时
VexControl vcon;
LibVEX_default_VexControl(&vcon);

// 设置跟踪标志
vta.traceflags = 0xFF;  // 二进制 11111111 = 十进制 255
```

### **理解输出**

以一个简单的 `mov %rax, %rbx` 指令为例：

1. **Front end（客户指令→IR）**：
   ```
   48 89 c3                    // 原始机器码
   t0 = GET:I64(guest_RAX)     // 读取RAX
   PUT(guest_RBX) = t0         // 写入RBX
   ```

2. **Instruction selection（IR→虚拟指令）**：
   ```
   v-MoveL %vR30, %vR10        // 虚拟寄存器
   ```

3. **Register allocation（虚拟寄存器→物理寄存器）**：
   ```
   MoveL %r10, %rbx            // 实际物理寄存器
   ```

4. **Assembly（最终机器码）**：
   ```
   4c 89 d3                    // 宿主机器码
   ```

### **实用技巧**

1. **重定向到文件**：
   ```bash
   valgrind --trace-flags=11111111 ./program 2>&1 | tee trace.log
   ```

2. **只追踪特定地址范围**：
   ```bash
   valgrind --trace-flags=11111111 \
            --trace-addr-begin=0x400000 \
            --trace-addr-end=0x401000 \
            ./program
   ```

3. **结合反汇编器查看**：
   ```bash
   # 先反汇编原程序
   objdump -d ./program > program.asm
   
   # 然后对照着看翻译过程
   valgrind --trace-flags=10000001 ./program
   ```

这样你就能完整地看到从客户指令→VEX IR→宿主指令的整个翻译过程了！