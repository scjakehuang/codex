# Codex 真实调用链 · 从「1+1等于几」到 Turn 完成

本轮使用 `gpt-6.2-sol`，推理强度为 `high`，提问「1+1等于几」，最终回复 `1+1=2`。Langfuse 的 Trace 耗时为 **13.894 秒**。其中原生采样 Span 为 **9.747 秒**，采样结束后同步等待 Stop Hook **3.945 秒**，两段合计约占整条 Trace 的 **98.5%**。 [打开原始 Trace](https://langfuse.t.17usoft.com/project/cmv0db1i10008s10egitny0x2/traces/82b8befd359a285108466ee3e39d8873?timestamp=2026-11-30T07:08:29.615Z)

| 标识 | 实测值 |
| --- | --- |
| Trace ID | `82b8befd359a285108466ee3e39d8873` |
| Thread ID | `01a22b47-9541-77d1-bb79-5e96cd9114df` |
| Turn ID | `01a22b48-a035-7402-8bcf-11e5b7a3f547` |
| 基准时刻 | 2026-11-30 15:08:29.615 上海时间 / 07:08:29.615 UTC |
| 运行时 | 客户端 `codex-tui 0.170.0`，App Server `0.172.0`，`unix_socket` 传输 |
| 拉取校验 | 10 页，953 个唯一 Observation，与 Trace 详情中的 ID 集合完全一致，所有非根节点的父节点均可解析 |

[上下文组装](#上下文组装--从-turncontext-到模型请求) · [Skill 加载与使用](#skill-加载与使用--目录发现正文加载提示注入) · [Tool 加载与使用](#tool-加载与使用--注册暴露执行回填) · [MCP 使用](#mcp-使用--从服务目录到具体工具调用)

## 按执行时间看的调用流程

箭头表示执行推进或汇合，时间统一相对 Trace 基准时刻。模型输出记录和 Hook 运行取自本轮观测，并用原地 Rollout 的 `task_complete` 确认终态。

```mermaid
flowchart TB
    input["Codex TUI 提交 1+1等于几"] --> rpc["Unix socket JSON-RPC · turn/start · 72 ms"]
    rpc --> dispatch["Core 接收 Turn · 构建 TurnContext · 61 ms"]
    dispatch --> skills["skills_for_config → build_skill_outcome · 56 ms"]
    dispatch -.-> ack["App Server 提交回执 · 约 +71 ms"]
    skills --> step["session_task.turn → run_turn → step_context.capture"]
    step --> agents["agents_md.refresh → instructions.load · 76 ms"]
    step --> mcp["MCP 快照捕获与绑定 · 15 ms"]
    mcp --> tools["built_tools → build_tool_router · 59 ms"]
    agents --> prep["上下文写入、Skill 提示处理与模型输入组装"]
    tools --> prep
    prep --> sample["run_sampling_request · +193 至 +9,940 ms"]
    sample --> http["HTTP POST /responses · 8,435 ms"]
    http --> stream["receiving_stream · 1,310 ms"]
    stream --> answer["Core 记录最终回答 1+1=2 · +9,762 ms"]
    answer --> stop["采样结束后进入 run_turn_stop_hooks · +9,940 ms"]
    stop --> langfuse["全局 Langfuse Stop Hook · 3,944 ms"]
    stop --> gitai["全局 Git AI checkpoint · 23 ms"]
    stop --> project["项目 session-end-hook.sh · 129 ms"]
    langfuse --> done["三个 Hook 完成等待 · task_complete · +13,886 ms"]
    gitai --> done
    project --> done
    done --> flush["Rollout 收尾刷盘 · +13,890 至 +13,892 ms"]

    classDef io fill:#e7f5ff,stroke:#1971c2,color:#16324a
    classDef context fill:#fff4e6,stroke:#e67700,color:#4a2b06
    classDef model fill:#e5dbff,stroke:#5f3dc4,color:#32215d
    classDef hook fill:#ffe8cc,stroke:#d9480f,color:#4b2110
    classDef result fill:#d3f9d8,stroke:#2f9e44,color:#153b1e
    class input,rpc,ack io
    class dispatch,skills,step,agents,mcp,tools,prep context
    class sample,http,stream model
    class stop,langfuse,gitai,project hook
    class answer,done,flush result
```

| 阶段 | 相对时刻 | 可确认的结果 |
| --- | --- | --- |
| RPC 提交 | `−1 → +71 ms` | `turn/start` Span 覆盖提交与回执。Trace 的入口时刻比原生根 Span 的毫秒时间戳晚 1 ms |
| 准备上下文 | `+8 → +193 ms` | 构建 TurnContext、加载指令、绑定 MCP 目录、构建工具路由，随后进入采样 |
| Responses HTTP | `+194 → +8,629 ms` | `model_client.stream_responses_api` 发起一次 `POST /responses`，接着进入流消费。该区间包含请求及响应流建立的等待，服务端排队与推理各自占用多少无法从这条 Trace 独立计算 |
| 消费模型输出 | `+8,629 → +9,939 ms` | 流接收与输出项处理交错。Rollout 在 `+9,194 ms` 记下 Reasoning Item 完成，在 `+9,762 ms` 记下最终 `AgentMessage` 完成 |
| Stop Hook | `+9,940 → +13,885 ms` | 三个命令的启动相差 2 ms，并行运行。最慢的 Langfuse Hook 决定这段等待时间 |
| 结束 | `+13,886 ms` | Rollout 记录 `task_complete`。本地历史将 Turn 标为 `completed`，尾部仍有 Rollout 刷盘 |

从 Core 记录最终回答到 `task_complete` 相隔 **4.124 秒**。本 Trace 能测得这段服务端收尾时间。TUI 首次显示文字的时点未记录，用户屏幕上的首字等待时间因此无法计算。 [App Server 提交](../../../codex-rs/app-server/src/request_processors/turn_processor.rs#L772) · [增量通知协议](../../../codex-rs/app-server-protocol/src/protocol/common.rs#L2149) · [终态通知](../../../codex-rs/app-server/src/bespoke_event_handling.rs#L1435)

## 按父子关系看的真实 Span 树

下图保留关键节点的实际 `parentObservationId` 关系。点线穿过一个或多个已折叠的中间 Span，其余连线都是直接父子关系。图中的时间是各节点自己的观测区间，相邻节点可以重叠。

```mermaid
flowchart TB
    root["turn/start · cc896f0c3947f2fc · 72 ms"]
    root --> queue["app_server.serialized_request_queue"]
    root --> op["op.dispatch.turn_input"]
    op --> turninput["codex.turn_input"]
    turninput --> build["turn_context.build"]
    build --> skills["skills_for_config"]
    skills --> outcome["build_skill_outcome · 615 个文件操作"]
    turninput --> session["session_task.turn"]
    session --> task["session_task.run"]
    task --> run["run_turn"]
    run --> step["step_context.capture"]
    step --> agents["agents_md.refresh"]
    step --> mcp["mcp.runtime.resolve_for_step"]
    mcp --> binding["mcp.binding.capture"]
    step --> built["built_tools"]
    built --> router["build_tool_router"]
    run --> sampling["run_sampling_request"]
    sampling --> attempt["try_run_sampling_request"]
    attempt -.-> provider["model_client.stream_responses_api · 8.435 s"]
    attempt --> receiving["receiving_stream · 1.310 s"]
    run --> hooks["run_turn_stop_hooks · 3.945 s"]
    hooks --> upload["codex.hooks.command · 顺序号 0"]
    hooks --> checkpoint["codex.hooks.command · 顺序号 3"]
    hooks --> continuance["codex.hooks.command · 顺序号 6"]
    root --> turnoverlay["插件 Codex Turn · dd3503fb479f93c4"]
    turnoverlay --> llmoverlay["插件 LLM · d7d5a0963a3fd949 · 170 ms"]

    classDef overlay fill:#e7f5ff,stroke:#1971c2,color:#16324a
    class turnoverlay,llmoverlay overlay
```

`turn/start` 在约 72 ms 后结束，`session_task.turn` 随后继续运行至 `+13,893 ms`。App Server 将 Turn 提交给异步运行时，OTel 通过继承 Trace 上下文把后续工作挂在 RPC 根节点下。查看整轮耗时应使用 Trace 外包时间或运行时根节点。`app_server.serialized_request_queue` Span 覆盖同一请求处理窗口，72 ms 无法直接解释为等待锁的时间。 [RPC Span 创建](../../../codex-rs/app-server/src/app_server_tracing.rs#L100) · [Core 启动或接入 Turn](../../../codex-rs/core/src/codex_thread.rs#L657)

## 根据本次 Trace 能看到的 Harness 实现

### 为什么一个算术题有 953 个 Observation

953 个 Observation 包含 939 个 `SPAN`、13 个 `GENERATION` 和 1 个 `AGENT`。其中 394 个 `fs.get_metadata` 加 237 个 `fs.read_file`，合计 **631 个文件系统操作**。`build_skill_outcome` 直接挂了 **381 次取元数据和 234 次读取**，这一批调用全部落在 56 ms 的 Skill 发现窗口里。其余文件操作分布于 `skills_for_config`、`turn_diff_display_roots` 和 `turn/start`。文件跨度只带调用位置和 `sandboxed` 等属性，具体路径和唯一文件数量无法从这些记录还原。 [Skill 加载与合并](../../../codex-rs/ext/skills/src/host_service.rs#L430) · [文件读取 Span](../../../codex-rs/exec-server/src/local_file_system.rs#L156) · [元数据 Span](../../../codex-rs/exec-server/src/local_file_system.rs#L203)

Step 层用 `tokio::join!` 并行刷新 `AGENTS.md` 和准备工具。实测 `agents_md.refresh` 和 MCP 解析均从 `+106 ms` 开始。工具分支捕获 MCP 绑定、读取目录与模型可见工具规格，然后构建路由。在 `skills.shadow_selection.rank` 中记录了 128 个目录条目。该跨度延续至 `+234 ms`，采样在 `+193 ms` 已经开始，46 ms 的排名跨度与采样区间有重叠。 [并行准备 StepContext](../../../codex-rs/core/src/session/mod.rs#L4840) · [MCP 绑定](../../../codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L295) · [构建工具路由](../../../codex-rs/core/src/tools/spec_plan.rs#L121)

本轮有 **0 次模型工具调用**。`receiving_stream` 下两次 `build_tool_call` 是输出项分流检查，对应本轮的 Reasoning 与最终 Message。实际工具调度要进入 `Ok(Some(call))` 分支，本次 Rollout 没有 `function_call` 或 `custom_tool_call` 项。Trace 还出现了 0 ms、无子节点的 `run_pre_sampling_compact` 检查。专门的压缩模型请求、记忆抽取、沙箱命令和权限审批在本轮记录里均未出现。 [模型输出项分流](../../../codex-rs/core/src/stream_events_utils.rs#L352) · [采样前压缩检查](../../../codex-rs/core/src/session/turn.rs#L1752)

### 一次模型请求，为什么页面有多个 GENERATION

原生调用链只有一次 `run_sampling_request`、一次 `try_run_sampling_request` 和一次 `model_client.stream_responses_api`。部分内部跨度在 Langfuse 中也被标为 `GENERATION`，包括 `get_model_info`、`built_tools` 和 `session_task.turn`。实际模型请求次数可以用 `/responses` 请求跨度与采样尝试跨度交叉核对。 [模型采样](../../../codex-rs/core/src/session/turn.rs#L2101) · [请求后流消费](../../../codex-rs/core/src/session/turn.rs#L3216)

这次模型输入为 **35,450 tokens**，其中缓存命中 **15,616**，非缓存输入 **19,834**。输出为 **25 tokens**，其中推理 **14**，其余输出 **11**。合计 **35,475 tokens**。插件的 `Codex Turn` 还统计了约 **103,023 个字符**的系统与注入上下文，包含基础指令、4 条开发者消息和 1 项注入上下文。字符统计描述的是插件重建的上下文，模型用量取自原生 Turn Span。 [Prompt 组装](../../../codex-rs/core/src/session/turn.rs#L2052) · [回查原生 `session_task.turn` 与插件 `Codex Turn`](https://langfuse.t.17usoft.com/project/cmv0db1i10008s10egitny0x2/traces/82b8befd359a285108466ee3e39d8873?timestamp=2026-11-30T07:08:29.615Z)

### 为什么有问答原文，又能看到原生调用链

`codex-app-server` 导出 951 个原生 Observation，`langfuse-sdk` 补入 `Codex Turn` 和 `LLM` 两个 Observation。全局 Hook `~/.codex/hooks/langfuse-current-turn.mjs` 从本地 Rollout 读出当前 Turn，取 `task_started.trace_id`，在 Langfuse 找到对应的 `turn/start` Span。它把原生 Trace ID 和根 Span ID 传入插件，再按同一个 Trace ID 写入顶部 `Input` 与 `Output`。因此 `Codex Turn` 是 `turn/start` 的一个独立子节点，下面的 `LLM` 是补传时从 Rollout 重建的 Generation。它的起止时间分别与本轮最终 `response_item` 和 Token 计数事件的时间戳一致，区间为 170 ms。模型采样耗时可从原生的 9.747 秒 Span 获得。

三个 Stop Hook 命令的来源可用 `hook.source`、`hook.display_order` 和当时的 Hook 配置对照。同步 Hook 逐个进入 `FuturesUnordered`，Turn 在这组结果收齐后进入终态。`hook.command_outcome=completed` 表示进程已返回，原生 Span 没有保存退出码。本轮问答已写入了 Langfuse，三个 Hook 各自的退出码无法从这些 Span 读到。 [Hook 分派](../../../codex-rs/hooks/src/engine/dispatcher.rs#L161) · [命令结果和退出码](../../../codex-rs/hooks/src/engine/command_runner.rs#L350)

## 关键节点源码走读

以下流程从本轮的真实 Span 和 Rollout 出发。图中虚线表示由源码确认、在本轮未触发的执行分支。节点耗时沿用本轮 Trace 的相对时间。源码对应本地 checkout `afe555b9d3`，运行时版本见文首。

### 上下文组装 · 从 TurnContext 到模型请求

```mermaid
flowchart TB
    turn["turn_context.build · 61 ms · 解析本轮配置"]
    turn --> step["step_context.capture · 76 ms · 固定当前 Step 的环境和模型"]
    step --> instructions["agents_md.refresh · 工作区指令"]
    step --> capabilities["Skill 快照、MCP 绑定和工具路由"]
    instructions --> state["world_state.build · 建立工作状态"]
    capabilities --> state
    state --> baseline{"已有 reference_context_item？"}
    baseline -->|"本轮写入初始上下文"| full["合成指令和环境消息 · 记录完整基线"]
    baseline -.->|"有基线时"| delta["比较 WorldState · 写入发生变化的片段"]
    full --> user["记录本轮用户输入"]
    delta -.-> user
    user --> history["prepare_sampling_request_input · 克隆历史"]
    history --> prompt["build_prompt · 输入项、基础指令和模型可见工具"]
    prompt --> request["ResponsesApiRequest · POST /responses"]
```

1. **先定本轮配置，再捕获当前 Step 的依赖。** `TurnContext` 解析模型和回合配置，并准备 Host Skill 快照。`capture_step_context_inner` 在同一段锁作用域里读取 Step 设置和环境快照，随后释放锁，等待实际准备工作。`AGENTS.md` 刷新与工具准备并行进行，完成后得到供当前 Step 使用的设置、工作环境、MCP 绑定和工具路由。本轮两个准备分支均在 `+106 ms` 开始。 [TurnContext 构造](../../../codex-rs/core/src/session/turn_context.rs#L1363) · [捕获 StepContext](../../../codex-rs/core/src/session/mod.rs#L4557) · [并行汇合](../../../codex-rs/core/src/session/mod.rs#L4840)
2. **把环境状态转成模型可消费的历史项。** `record_context_updates_and_set_reference_context_item` 读取已保存的参考上下文。有基线时，渲染当前 `WorldState` 的变化并更新基线。需要首个上下文前缀时，`assemble_initial_context` 收集开发者和扩展片段，保留消息角色及放置顺序，再把内容和基线写入会话。多个任务同时尝试初始化时，可以先各自计算，只有拿到发布许可且再次检查仍缺少基线的任务会写入。 [组装初始上下文](../../../codex-rs/core/src/session/mod.rs#L5339) · [参考上下文和发布许可](../../../codex-rs/core/src/session/mod.rs#L5785)
3. **把历史快照变成一次具体请求。** 采样前，Core 记录必要的环境变化与推理设置，再克隆当前历史。`build_prompt` 取这份输入和当前 `ToolRouter` 的模型可见规格。客户端构造模型请求时格式化输入、按适用模式处理基础指令及工具规格、加入推理参数，并发起流式请求。工具结果存在时也会作为历史项进入后续采样。 [准备采样输入](../../../codex-rs/core/src/session/turn.rs#L645) · [构造 Prompt](../../../codex-rs/core/src/session/turn.rs#L2052) · [序列化 Responses 请求](../../../codex-rs/core/src/client.rs#L1252)

| Rollout 记录 | 相对时间 | 本轮查到的内容 |
| --- | --- | --- |
| 上下文消息 | `+184 ms` | 4 条 `developer` 消息，包含基础指令、技能目录及权限相关片段。另有 1 条 `user` 角色的上下文消息，承载项目 `AGENTS.md` 和环境信息 |
| 用户输入 | `+189 ms` | 独立的 `user` 消息「1+1等于几」，随后有对应的 `UserMessage` 完成事件 |
| 模型采样 | `+193 ms` | 原生采样开始，最终统计输入 35,450 tokens |

这里的用户角色承担两种用途。带项目指令的 `response_item` 是上下文消息。带 `UserMessage` 事件的那条才是本轮用户实际提交的文本。插件把部分上下文重新归组展示，适合看摘要。需要分辨历史项的角色、顺序或来源时，可回查 Rollout。 [本轮上下文 Span 和回查 ID](#在-langfuse-里回查关键节点)

### Skill 加载与使用 · 目录发现、正文加载、提示注入

```mermaid
flowchart TB
    discover["skills_for_config · 获得有效 Skill 根目录"]
    discover --> cache["按配置查找 HostSkillsSnapshot"]
    cache -->|"本轮执行"| load["build_skill_outcome · 并发扫描和解析候选"]
    cache -.->|"命中已有快照"| catalog["合并目录项并渲染可用 Skill"]
    load --> catalog
    catalog --> pick["collect_explicit_skill_mentions · 读取输入中的指向"]
    pick -->|"本轮无显式匹配"| model["将目录和用户输入交给模型"]
    pick -.->|"显式匹配"| full["按需读取 Skill 正文 · 可检查 MCP 依赖"]
    full -.-> inject["SkillInstructions 片段进入会话历史"]
    inject -.-> model
    model -.->|"模型后续选用"| read["通过适用的文件或 Skill 资源接口读正文"]
```

1. **构建目录。** Host 解析项目、用户、系统和插件范围内的 Skill 根目录。未复用已初始化的配置快照时，`build_skill_outcome` 扫描候选 `SKILL.md`，解析头部名称、描述，并按条件检查 `agents/openai.yaml` 和插件命名空间信息。随后合并结果、应用可用性规则和禁用配置。目录渲染会把名称、描述和位置交给模型，目录项与完整操作指令分别走各自流程。该设计让模型可以先定位相关 Skill，再加载具体说明。 [根目录选择](../../../codex-rs/ext/skills/src/host_roots.rs#L91) · [配置快照](../../../codex-rs/ext/skills/src/host_service.rs#L382) · [正文头部和元数据解析](../../../codex-rs/ext/skills/src/loader/host.rs#L347) · [目录生成](../../../codex-rs/ext/skills/src/catalog_prompt.rs#L100)
2. **显式点名。** `collect_explicit_skill_mentions` 从输入解析结构化 Skill 引用和可识别的文本提及，再结合启用状态与同名歧义做匹配。`build_skills_and_plugins` 根据匹配结果走依赖检查，`load_skill_prompts` 读取选中的 Skill 正文并构造 `SkillInstructions` 片段。加载这些片段后，Core 将它们与其他注入项写入历史，接下来采样可以使用其中的操作步骤。 [显式选择](../../../codex-rs/ext/skills/src/selection.rs#L21) · [依赖检查和注入](../../../codex-rs/core/src/session/turn.rs#L1509) · [正文转提示片段](../../../codex-rs/ext/skills/src/host_prompt.rs#L70)
3. **模型按目录选用。** 对可隐式使用的 Skill，模型可以根据目录描述判断相关性。使用 Host 文件、executor 或云端 Skill 时，按目录给出的资源位置走对应读取入口。Skill 指令随后指导模型操作，实际调用哪个工具仍由采样输出及当前工具路由决定。 [目录的资源读取约定](../../../codex-rs/ext/skills/src/catalog_prompt.rs#L100) · [Skill 调用](skills.md#从用户提及到提示词片段)

**本轮定位。** `skills_for_config` 为 58 ms，`build_skill_outcome` 为 56 ms，其中能数到 381 次元数据查询和 234 次读取。后续 `skills.shadow_selection.rank` 记录了 128 个目录条目，其跨度与采样开始时间重叠。这个计数可用于看目录规模。Rollout 没有本轮选中 Skill 后注入的正文，也没有模型读取 Skill 的工具调用。 [实际 Span 树](#按父子关系看的真实-span-树) · [本轮文件操作统计](#为什么一个算术题有-953-个-observation)

### Tool 加载与使用 · 注册、暴露、执行、回填

```mermaid
flowchart TB
    step["step_context.capture · 取得当前能力"]
    step --> sources["内置工具、MCP、动态工具和扩展执行器"]
    sources --> registry["build_tool_router · 注册名称、规格和处理器"]
    registry --> specs["finalize_tool_router · 生成模型可见规格和可搜索工具"]
    specs --> prompt["Prompt 携带符合当前条件的工具规格"]
    prompt --> item["模型响应流 · handle_output_item_done"]
    item --> type{"build_tool_call 返回什么？"}
    type -->|"本轮 Ok(None)"| message["记录 Reasoning 或最终 Message"]
    type -.->|"Ok(Some(call))"| dispatch["按命名空间、工具名、call_id 调度"]
    dispatch -.-> admission["按工具类型进行准入、审批或沙箱准备"]
    admission -.-> result["记录工具结果 · 按 call_id 回填历史"]
    result -.-> prompt
```

1. **加载时形成两个运行时视图。** `build_tool_router` 收集本地核心能力、MCP、动态工具与扩展。登记到 Registry 的条目包含可执行处理器，经 `finalize_tool_router` 后还能获得模型可见的 `ToolSpec`。当前配置支持延迟暴露时，部分工具由 `tool_search` 按需发现。模型请求携带规格，运行时使用登记的处理器。把规格和处理器绑定在同一个 Step，可以让模型看到的工具与处理结果的路由使用同一组配置。 [路由构建](../../../codex-rs/core/src/tools/spec_plan.rs#L121) · [完成路由装配](../../../codex-rs/core/src/tools/spec_plan.rs#L368) · [生成模型可见规格](../../../codex-rs/core/src/tools/spec_plan.rs#L627)
2. **模型输出完成后才决定是否派发。** 流中的 `ResponseItem` 进入 `handle_output_item_done`。`build_tool_call` 把函数调用、受支持的客户端工具搜索或自定义工具调用转成 `ToolCall`，保留命名空间、参数和 `call_id`。正文和推理项沿普通消息分支记录。真正收到工具调用时，Core 先记录调用项，然后由运行时按工具的准入规则创建执行任务。 [输出项分流](../../../codex-rs/core/src/stream_events_utils.rs#L352) · [形成 ToolCall](../../../codex-rs/core/src/tools/router.rs#L286) · [工具执行及错误转换](../../../codex-rs/core/src/tools/parallel.rs#L148)
3. **用同一个 call_id 把结果接回模型。** 工具结果转换为可放进会话的响应项。Core 收集在途任务，把结果写入历史，在需要继续推理时开启下一次采样。可转换的调用错误同样可以作为工具结果交回模型，让它决定修正参数、调整方案或结束。 [收集并提交工具结果](../../../codex-rs/core/src/session/turn.rs#L3078) · [续采样判断](../../../codex-rs/core/src/session/turn.rs#L739)

**本轮定位。** `built_tools` 和 `build_tool_router` 约从 `+122 ms` 跑到 `+181 ms`，其中可见 `append_mcp_tools`、路由收尾和工具搜索构建的跨度。输出阶段有两次 `build_tool_call` 检查，和 Rollout 中完成的 Reasoning、最终 AgentMessage 对应。这一轮有 **0 次工具派发**，所以没有出现回填工具结果再采样的循环。 [真实 Span 与时间](#在-langfuse-里回查关键节点)

### MCP 使用 · 从服务目录到具体工具调用

```mermaid
flowchart TB
    resolve["mcp.runtime.resolve_for_step · 选定环境的有效 MCP 配置"]
    resolve --> refresh["按需刷新运行时 · 等待目录准备"]
    refresh --> binding["mcp.binding.capture · 捕获本 Step 的 McpBinding"]
    binding --> normalize["读取目录快照 · 将工具定义转为模型使用的格式"]
    normalize --> router["append_mcp_tools · 注册 MCP 工具到 ToolRouter"]
    router --> model["采样时可以按当前曝光策略使用 MCP 工具"]
    model -->|"本轮只输出最终文本"| done["结束采样"]
    model -.->|"模型发出 MCP 工具调用"| handler["McpHandler · 用当前 Step 的绑定解析工具"]
    handler -.-> approval["PreparedMcpCall · 解析参数和执行准入"]
    approval -.-> rpc["MCP 客户端发送 tools/call"]
    rpc -.-> out["返回结果并回填相同 call_id"]
    out -.-> model
```

1. **Step 从运行时获取一个 MCP 绑定。** `mcp_runtime_for_step` 根据当前环境和能力根目录判断运行时是否需要刷新。绑定缓存以目录版本为依据，可复用稳定的 `McpBinding`。需要重建时，会并发捕获各服务端的目录和连接信息。源码允许某些服务复用缓存目录，也允许在等待预算耗尽时略过仍未就绪的可选服务。显式依赖或所选插件要求的服务，按更严格的准备条件处理。 [Step 解析入口](../../../codex-rs/core/src/session/mcp.rs#L494) · [绑定缓存与版本校验](../../../codex-rs/codex-mcp/src/runtime.rs#L599) · [服务端目录收集](../../../codex-rs/codex-mcp/src/connection_manager/tool_catalog.rs#L295)
2. **目录描述注册为工具，连接留在绑定里。** `mcp.tools.prepare_for_model` 准备可供注册的工具定义。`append_mcp_tools` 再按服务和曝光配置生成规范名称、参数 schema 与 Handler，写入普通工具路由。Handler 复用的是工具定义。调用时会从当前 Step 的绑定解析实际服务端与连接，由 `PreparedMcpCall` 携带调用所需的信息。这种分工让目录可以稳定复用，同时让实际执行遵循当前连接和权限。 [工具目录预处理](../../../codex-rs/codex-mcp/src/connection_manager.rs#L338) · [MCP 工具曝光与处理器缓存](../../../codex-rs/core/src/mcp_tool_exposure.rs#L133) · [根据绑定准备调用](../../../codex-rs/codex-mcp/src/binding.rs#L87)
3. **一次真正的 MCP 调用从模型的工具输出开始。** `McpHandler` 接收路由后的调用，Core 解析 JSON 参数并校验可用的连接和策略。根据工具与服务的配置，执行前可能产生审批或交互请求。通过后，客户端通过 MCP 发送 `tools/call`，服务端返回内容或错误，Codex 投影为工具结果与客户端事件。要追具体请求，可以从 Call ID 找到 `McpToolCall` 事件和同一个调用的工具 Span。 [MCP Handler](../../../codex-rs/core/src/tools/handlers/mcp.rs#L178) · [解析 MCP 调用](../../../codex-rs/core/src/mcp_tool_call.rs#L161) · [准入并执行](../../../codex-rs/core/src/mcp_tool_call.rs#L485) · [MCP 客户端调用](../../../codex-rs/rmcp-client/src/rmcp_client.rs#L1091)

**本轮定位。** `mcp.runtime.resolve_for_step` 与 `mcp.binding.capture` 均从 `+106 ms` 开始，约 15 ms 后结束。绑定下面出现了目录读取、准备模型规格和规范化的跨度，后面接到工具路由构建。目录快照可来自运行时已经维护的连接或缓存。仅凭 `mcp.catalog.read_snapshot` 无法推断这一轮发了几次网络 `tools/list`。本轮 **没有观察到 `tools/call` 或 MCP 工具结果**。 [运行时和目录回查](#在-langfuse-里回查关键节点)

## 在 Langfuse 里回查关键节点

| 节点 | Observation ID | 关注字段 |
| --- | --- | --- |
| `turn/start` | `cc896f0c3947f2fc` | `rpc.transport`、`turn.id`、`service.version` |
| `turn_context.build` | `388645137acee397` | 完整 TurnContext 构建，及其下的 Skill 发现 |
| `build_skill_outcome` | `2810d575bd742f20` | 文件系统子调用 |
| `step_context.capture` | `96001a150b15751d` | 指令刷新、MCP、工具准备的重叠区间 |
| `record_context_updates_and_set_reference_context_item` | `1b00c57e6b0c5b3c` | 上下文消息及基线发布 |
| `run_turn.prepare_sampling_request_input` | `af0c9f25bcc5ab18` | 采样前克隆会话历史 |
| `skills.shadow_selection.rank` | `1c3ec68353453153` | 目录条目数及与采样的时间重叠 |
| `build_tool_router` | `5ae75cd3e7d06e06` | 工具规格注册、搜索和路由收尾 |
| `mcp.runtime.resolve_for_step` | `d502e87d24d1cef3` | 当前 Step 的 MCP 运行时解析 |
| `mcp.binding.capture` | `0ea481aaf1eab30f` | `catalog_capture` 与绑定准备 |
| `run_sampling_request` | `86b09adf7ff09787` | 模型采样总时长 |
| `model_client.stream_responses_api` | `2f7907a28cc81773` | `POST /responses`、`responses_http`、8.435 秒 |
| `receiving_stream` | `a8305323f09e9dc7` | 响应流消费及输出项处理 |
| `run_turn_stop_hooks` | `df3315dbbf280c20` | 三个并行命令及汇合耗时 |
| Langfuse Stop Hook | `53367ff885d6803d` | 顺序号 0，3.944 秒 |
| Git AI Stop Hook | `46ed255b5b70e2bf` | 顺序号 3，23 ms |
| 项目 Stop Hook | `0b60229c247baa65` | 顺序号 6，129 ms |
| 插件 `Codex Turn` | `dd3503fb479f93c4` | 问答、上下文统计、`codex.tool_call_count=0` |
| 插件 `LLM` | `d7d5a0963a3fd949` | 从 Rollout 重建的模型摘要和 Token 用量 |

[运行时与 TUI 通信](runtime.md) · [上下文管理](context.md) · [工具调用](tools.md) · [可观测性](observability.md) · [返回 Harness 总图](../agent-execution-flow-v2.md)
