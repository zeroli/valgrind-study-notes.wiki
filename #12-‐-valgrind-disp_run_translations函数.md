## 函数概述

这是 Valgrind 的主调度循环，负责运行所有翻译后的代码块（包括无重定向的代码）。

## 函数签名

```c
void VG_(disp_run_translations)( UWord* two_words,    // %rdi
                                 void*  guest_state,  // %rsi
                                 Addr   host_addr );  // %rdx
```

## 主要组成部分

### 1. **前导码（Preamble, 行61-106）**

保存调用者的上下文并设置执行环境：

- **保存寄存器**：将所有通用寄存器（%rax-%r15, %rbp）压栈保存
- **初始化 FPU**：
  - `finit` - 初始化 FPU
  - 设置控制字为 `0x027F`（VEX 代码期望的默认模式）
- **初始化 SSE**：设置 MXCSR 为 `0x1F80`（默认 SSE 控制模式）
- **设置方向标志**：`cld` 清除方向标志
- **设置客户状态指针**：`%rbp` = guest_state
- **跳转到代码缓存**：`jmpq *%rdx` 直接跳转到翻译后的代码

### 2. **后记（Postamble, 行108-174）**

当翻译代码无法继续时返回这里：

- **返回值**：%rax 保存 TRC（Translation Return Code），%rdx 可选保存额外信息
- **完整性检查**（非 ENABLE_INNER 模式）：
  - 验证 FPU 控制字仍为 `0x027F`
  - 验证 MXCSR 仍为 `0x1F80`
  - 若检查失败，设置 `VG_TRC_INVARIANT_FAILED`
- **恢复现场**：弹出所有保存的寄存器并返回

### 3. **继续点（Continuation Points, 行176-319）**

处理各种退出场景：

#### a) **Chain me to slow entry point**（行178-188）
- 用于代码块链接到慢速入口
- 返回 `VG_TRC_CHAIN_ME_TO_SLOW_EP` 和返回地址

#### b) **Chain me to fast entry point**（行190-200）
- 用于代码块链接到快速入口
- 返回 `VG_TRC_CHAIN_ME_TO_FAST_EP` 和返回地址

#### c) **Indirect jump**（行202-306）
- 处理间接跳转，实现快速翻译缓存查找
- **4路组相联缓存**：
  - 计算哈希：`setNo = (guest >> bits) ^ guest & mask`
  - 依次检查 way 0-3
  - 命中时将该项交换到更高优先级位置（LRU 策略）
  - 未命中返回 `VG_TRC_INNER_FASTMISS`

#### d) **Assisted jump**（行308-312）
- 处理辅助跳转（如系统调用）
- TRC 值存储在 %rbp 中

#### e) **Event check failed**（行314-318）
- 事件计数器归零时触发
- 返回 `VG_TRC_INNER_COUNTERZERO`

## 关键特性

1. **高效的缓存查找**：使用 4 路组相联缓存和 LRU 替换策略
2. **完整性保护**：检查 FPU/SSE 状态是否被意外修改
3. **多种退出机制**：支持链接、间接跳转、事件检查等多种场景
4. **寄存器约定**：%rbp 固定作为 guest_state 指针

这是 Valgrind 动态二进制插桩的核心，所有被监控的代码都通过这个函数执行。