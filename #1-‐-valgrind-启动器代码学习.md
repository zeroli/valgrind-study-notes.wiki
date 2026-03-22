## launcher-linux.c 代码逻辑流程分析

这是 Valgrind 在 Linux 系统上的启动器程序，负责选择正确的平台并启动相应的工具。以下是详细的逻辑流程：

### **核心函数与流程**

#### **1. `main()` 函数 - 主流程**
```
启动 → 解析命令行 → 选择平台 → 构建工具路径 → 执行工具
```

**详细步骤：**

1. **初始化调试日志系统**
   - 预扫描命令行参数，统计 `-d` 选项（日志级别）
   - 查找工具名称（`--tool=` 参数）
   - 查找客户端程序名称（第一个非选项参数或 `--` 后的参数）

2. **确定工具名称**
   - 如果指定了 `--tool=`，使用指定的工具
   - 否则默认使用 memcheck

3. **选择执行平台**
   - 如果没有客户端程序，使用默认平台（`VG_PLATFORM`）
   - 如果有客户端程序，调用 `select_platform()` 检测平台
   - 如果检测失败，回退到默认平台

4. **确定启动器路径**
   - 通过 `readlink("/proc/self/exe")` 获取当前执行文件的绝对路径
   - 动态分配缓冲区，处理路径过长的情况
   - 如果读取失败，使用空字符串（会导致 `--trace-children=yes` 失败）

5. **设置环境变量**
   - 添加 `VALGRIND_LAUNCHER=<launcher_path>` 到环境变量
   - 从环境变量获取 `VALGRIND_LIB`（库目录），如果未设置则使用默认值

6. **构建并执行工具**
   - 构建工具路径：`<valgrind_lib>/<toolname>-<platform>`
   - 使用 `execve()` 执行工具程序
   - 如果执行失败，输出错误信息并退出

---

#### **2. `select_platform()` 函数 - 平台检测**
```
打开文件 → 读取文件头 → 判断文件类型 → 解析架构信息 → 返回平台字符串
```

**文件类型处理：**

**A. Shell 脚本（`#!` 开头）**
   - 解析 shebang 行，提取解释器路径
   - 递归调用 `select_platform()` 检测解释器的平台
   - 如果没有指定解释器，使用默认 shell（`/bin/sh` 或 `/system/bin/sh` for Android）

**B. ELF 可执行文件（魔数 `\x7fELF`）**
   - 根据 `EI_CLASS` 判断 32 位或 64 位
   - 根据 `EI_DATA` 判断字节序（LSB/MSB）
   - 根据 `e_machine` 判断 CPU 架构

**支持的平台：**

**32 位平台（ELFCLASS32）：**
- `x86-linux` (EM_386, little-endian)
- `x86-solaris` (EM_386, little-endian, Solaris)
- `arm-linux` (EM_ARM, little-endian)
- `mips32-linux` (EM_MIPS, O32 ABI)
- `nanomips-linux` (EM_NANOMIPS)
- `ppc32-linux` (EM_PPC, big-endian)

**64 位平台（ELFCLASS64）：**
- `amd64-linux` (EM_X86_64, little-endian)
- `amd64-solaris` (EM_X86_64, little-endian, Solaris)
- `arm64-linux` (EM_AARCH64, little-endian)
- `mips64-linux` (EM_MIPS, 64-bit)
- `ppc64le-linux` (EM_PPC64, little-endian)
- `ppc64be-linux` (EM_PPC64, big-endian)
- `s390x-linux` (EM_S390, big-endian)

---

#### **3. `find_client()` 函数 - 查找可执行文件**
```
检查是否绝对路径 → 在 PATH 环境变量中搜索 → 验证可执行权限 → 返回完整路径
```

- 如果客户端名称包含 `/`，直接返回
- 否则在 `PATH` 环境变量的每个目录中查找
- 使用 `access(R_OK|X_OK)` 验证文件可读且可执行

---

#### **4. `barf()` 函数 - 致命错误处理**
- 格式化输出错误信息到 stderr
- 以 `"valgrind: Cannot continue: "` 开头
- 调用 `exit(1)` 终止程序

---

### **关键数据流**

```
命令行参数 → toolname, clientname, loglevel
     ↓
clientname → select_platform() → platform (如 "amd64-linux")
     ↓
valgrind_lib + toolname + platform → toolfile (如 "/usr/lib/valgrind/memcheck-amd64-linux")
     ↓
execve(toolfile, argv, new_env) → 启动实际的 Valgrind 工具
```

---

### **错误处理策略**

1. **内存分配失败** → `barf()` 终止
2. **无法打开客户端文件** → 返回 NULL（使用默认平台）
3. **无法读取 `/proc/self/exe`** → 警告继续（但 `--trace-children` 会失败）
4. **无法执行工具** → 输出错误并退出

---

### **总结**

该启动器是一个智能包装器，它的核心任务是：
1. **自动检测目标程序的架构**（32/64位、CPU类型、操作系统）
2. **选择匹配的 Valgrind 工具二进制文件**
3. **传递环境变量和参数给实际的工具**
4. **处理跨架构场景**（如在 64 位系统上运行 32 位程序）

这种设计使得用户只需调用 `valgrind` 命令，无需关心底层的平台差异。
