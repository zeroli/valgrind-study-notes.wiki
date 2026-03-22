## Valgrind 线程管理机制

### 1. **核心数据结构**

**ThreadState 结构** (pub_core_threadstate.h):
- `ThreadId tid` - 线程标识符（即 `VG_(threads)[]` 数组的索引）
- `ThreadStatus status` - 线程当前状态
- `VgSchedReturnCode exitreason` - 线程退出原因
- `ThreadArchState arch` - 架构相关的寄存器状态（包括 Vex guest state）
- `ThreadOSstate os_state` - OS 相关状态（lwpid、栈信息等）

**线程状态机**:
```
Empty → Init → Runnable ⟷ WaitSys/Yielding
  ↑                 ↓
  └──── Zombie ─────┘
```

- `VgTs_Empty`: 线程槽位未使用
- `VgTs_Init`: 刚分配
- `VgTs_Runnable`: 准备运行
- `VgTs_WaitSys`: 等待系统调用完成
- `VgTs_Yielding`: 暂时让出 CPU
- `VgTs_Zombie`: 退出前的瞬态

### 2. **全局线程表**

```c
ThreadState *VG_(threads);  // 动态分配的线程数组
ThreadId VG_(running_tid);  // 当前运行的线程ID
```

- 线程数组在 `VG_(init_Threads)()` 时动态分配
- 索引 [0] 永不使用，主线程固定为 ThreadId = 1
- 最大线程数由 `VG_N_THREADS` 决定

### 3. **Big Lock（大锁）机制**

Valgrind 使用"CPU Big Lock"实现串行化执行：

**核心原理** (scheduler.c):
```
任何时刻只允许一个客户端线程运行。这是通过 CPU Big Lock (the_BigLock) 控制的。
线程要执行客户端代码或操作共享状态时，必须持有 the_BigLock。
```

**关键函数**:
- `VG_(acquire_BigLock)(tid, who)` - 获取锁，标记线程为 Runnable
- `VG_(release_BigLock)(tid, state, who)` - 释放锁，设置睡眠状态

### 4. **调度器架构**

**`VG_(scheduler)(ThreadId tid)` 主循环** (scheduler.c):

```c
VgSchedReturnCode VG_(scheduler)(ThreadId tid) {
    while (!VG_(is_exiting)(tid)) {
        // 时间片耗尽时
        if (dispatch_ctr == 0) {
            VG_(release_BigLock)(tid, VgTs_Yielding, ...);
            // ---- 让出 CPU ----
            VG_(acquire_BigLock)(tid, ...);
            // ---- 重新获得 CPU ----
            
            // 执行调度维护工作
            scheduler_sanity(tid);
            VG_(poll_signals)(tid);
            dispatch_ctr = SCHEDULING_QUANTUM; // 重置时间片
        }
        
        // 运行线程一段时间
        run_thread_for_a_while(&trc, &dispatch_ctr, tid, ...);
        
        // 处理运行结果（系统调用、信号、链接等）
        switch (trc[0]) {
            case VEX_TRC_JMP_SYS_SYSCALL: handle_syscall(...); break;
            case VEX_TRC_JMP_CLIENTREQ: do_client_request(...); break;
            // ...
        }
    }
}
```

### 5. **时间片调度**

- **调度量子**: `SCHEDULING_QUANTUM = 100000` 基本块
- 每个线程运行固定数量的基本块后让出 CPU
- 通过 `dispatch_ctr` 计数器跟踪剩余时间片

### 6. **线程创建与销毁**

**分配线程** (scheduler.c):
```c
ThreadId VG_(alloc_ThreadState)(void) {
    for (i = 1; i < VG_N_THREADS; i++) {
        if (VG_(threads)[i].status == VgTs_Empty) {
            VG_(threads)[i].status = VgTs_Init;
            return i;
        }
    }
    VG_(core_panic)("Max number of threads is too low");
}
```

**线程生命周期**:
1. 客户端调用 `clone()`/`pthread_create()` 等系统调用
2. Valgrind 拦截该调用，创建相同的进程结构
3. 分配 `ThreadState`，初始化状态
4. 新线程运行时调用 `VG_(scheduler)()`
5. 退出时设置 `exitreason`，状态转为 `VgTs_Zombie`

### 7. **关键特性**

- **串行执行**: 同一时刻只有一个线程运行，避免并发问题
- **透明性**: Valgrind 不创建额外线程，完全模拟内核的线程结构
- **协作式调度**: 线程在系统调用阻塞时主动释放锁
- **每线程调度器**: `VG_(scheduler)` 在每个线程内运行，仅在线程退出时返回

### 8. **系统调用处理**

当线程执行阻塞系统调用时：
```c
VG_(release_BigLock)(tid, VgTs_WaitSys, "syscall");
// 执行真实的系统调用
VG_(acquire_BigLock)(tid, "syscall");
```

这允许其他线程在当前线程阻塞时运行。

这种设计使 Valgrind 能够精确控制线程执行，同时保持工具的确定性和可重现性，这对于内存检测、数据竞争检测等工具至关重要。