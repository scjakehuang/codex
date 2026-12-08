# 并发与子 Agent

并发发生在三个可独立核对的地方。模型流和工具执行可以交叠。可并行的工具可以共享执行窗口。支持多 Agent 的路径还可以管理独立子线程。

## 流程图

```mermaid
flowchart TB
    stream["模型流或完整响应给出工具调用"] --> runtime["工具运行时接收调用"]
    runtime --> gate{"工具声明支持并行？"}
    gate -->|是| shared["取得共享读锁"]
    gate -->|否| exclusive["取得独占写锁"]
    shared --> run["执行对应处理器"]
    exclusive --> run
    run --> drain["收集工具结果并记录"]
    delta["模型流与用户补充输入"] -.-> queue["处理输入队列与取消信号"]
    queue -.-> runtime
    drain --> next["满足续跑条件时重新采样"]
    run -.->|委派工具| quota["校验子 Agent 规模及嵌套深度"]
    quota -->|获准| child["启动子线程，交换输入或等待状态"]
    child --> drain
    quota -->|限制命中| drain
```

## 功能流程

1. **协调工具并发。** 工具运行时检查 `tool_supports_parallel`，通过共享读锁或独占写锁控制执行重叠。模型流可持续消费，采样结束时收集仍在途的工具输出。 [并发能力](../../../codex-rs/core/src/tools/parallel.rs#L201) · [读写锁](../../../codex-rs/core/src/tools/parallel.rs#L339) · [结果收集](../../../codex-rs/core/src/session/turn.rs#L4002)
2. **给新输入和取消留出边界。** 用户补充指令进队列。运行时按采样配置在合适的时点处理输入，工具任务使用取消信号。Core 在完成本次采样和工具收尾后，重新判断还要处理哪些输入。 [输入队列](../../../codex-rs/core/src/session/input_queue.rs#L380) · [队列与续跑](../../../codex-rs/core/src/session/turn.rs#L707) · [工具收尾](../../../codex-rs/core/src/session/turn.rs#L4012)
3. **限制委派规模。** 多 Agent 分支检查允许的子线程容量和嵌套深度。子线程有自己的执行状态，父线程可以发送输入、查询状态或等待完成。 [深度检查](../../../codex-rs/core/src/tools/handlers/multi_agents/spawn.rs#L53) · [容量限制](../../../codex-rs/core/src/agent/registry.rs#L102) · [等待状态](../../../codex-rs/core/src/tools/handlers/multi_agents/wait.rs#L319)

**设计亮点**。同一采样内的工具并发和跨线程委派各有独立边界。工具的并行资格、子线程的规模上限和每次采样的结果收集时点都能从运行时源码追到。 [工具运行时](../../../codex-rs/core/src/tools/parallel.rs#L339) · [子线程登记](../../../codex-rs/core/src/agent/registry.rs#L235)

## 执行顺序、完成顺序、写历史顺序

假定同一响应依次给出读 A、读 B、独占操作 C，并假定 A、B 的处理器都声明支持并行。`tool_supports_parallel` 从注册表读能力，两次读操作可以同时持 `parallel_execution` 的读锁。C 需要写锁，执行阶段无法与仍持锁的 A、B 重叠。这个锁属于工具运行时，其范围不能直接推导为整个进程所有会话的全局互斥。[能力查询](../../../codex-rs/core/src/tools/router.rs#L275) · [锁的取得与持有范围](../../../codex-rs/core/src/tools/parallel.rs#L339)

流式路径为工具启动执行任务，并把待收集结果放进 `FuturesOrdered`。即使 B 先完成，遍历队列也会先产出 A。这让执行耗时可以重叠，同时保持模型历史里结果的稳定次序。代价是队首等待：若 A 因审批长时间挂起，B 已经就绪也无法先通过这条结果队列写入。界面上的实时事件和模型下一次读到的历史可以具有不同的可见时点。[任务启动](../../../codex-rs/core/src/tools/parallel.rs#L201) · [有序队列](../../../codex-rs/core/src/session/turn.rs#L3240) · [收集](../../../codex-rs/core/src/session/turn.rs#L4002)

**取消落在哪个阶段很重要。** 等锁时使用可取消的等待，获得锁后还会重新检查会话是否允许新工具启动。如果一个同伴在它等待时耗尽了额度，可以返回 `Aborted(BeforeDispatch)`。即使两个调用在同一采样时都被模型提出，运行时仍可在真正开始前拒绝后一个。源码的观测测试专门区分取消分派与有处理器工作量的情况。[准入后检查](../../../codex-rs/core/src/tools/parallel.rs#L359) · [取消时的工作量测试](../../../codex-rs/core/src/tools/parallel_observation_tests.rs#L20)

### 子 Agent 为什么先预留配额

假设只剩一个子线程名额，两个并发调用都试图 spawn。若先查询数量、异步创建完线程再登记，两者都有机会读到同一个空位。`reserve_spawn_slot` 在启动前预留容量，以 `SpawnReservation` 持有这份责任。成功后 `commit` 把配额归属转给已登记的 Agent；失败或提前返回则由 `Drop` 释放未提交的槽位和预留路径。已提交的线程在显式 release 时释放容量。昵称的已用记录还有独立的复用规则，不能由容量回滚推断所有身份字段都回滚。[预留](../../../codex-rs/core/src/agent/registry.rs#L102) · [提交与析构](../../../codex-rs/core/src/agent/registry.rs#L391) · [容量生命周期测试](../../../codex-rs/core/src/agent/registry_tests.rs#L76) · [失败时的昵称测试](../../../codex-rs/core/src/agent/registry_tests.rs#L197)

深度限制约束递归委派，容量限制约束同时占用的线程数。浅层任务也可能用尽容量，一条窄而深的委派链也可能先碰到深度限制。两类检查放在各自掌握状态的位置。[深度检查](../../../codex-rs/core/src/tools/handlers/multi_agents/spawn.rs#L53) · [深度边界测试](../../../codex-rs/core/src/agent/registry_tests.rs#L49)

[工具调用](tools.md) · [容错与恢复](reliability.md) · [返回总图](../agent-execution-flow-v2.md)
