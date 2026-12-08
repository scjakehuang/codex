# MCP

Codex 使用 MCP 客户端接入外部服务。MCP 工具的发现、模型可见性、执行与审批在不同阶段处理。

## 流程图

```mermaid
flowchart TB
    conf["读取运行时 MCP 配置与工作环境"] --> connect{"MCP 传输"}
    connect -->|stdio| local["启动本地服务端进程并握手"]
    connect -->|Streamable HTTP| remote["连接 HTTP 服务并握手"]
    local --> discover["发现工具等服务能力"]
    remote --> discover
    discover --> visible["按环境与配置筛选可见工具"]
    visible --> prompt["将工具规格加入步骤视图"]
    prompt --> invoke["模型发出 MCP 工具调用"]
    invoke --> check{"调用策略与审批"}
    check -->|允许| invoke_server["调用服务端工具"]
    check -->|未获准| error["返回拒绝或取消"]
    invoke_server --> sanitize["处理结果并构造成模型可见输出"]
    error --> history["按调用标识记录结果"]
    sanitize --> history
```

## 功能流程

1. **建立连接并发现能力。** Session 计算 MCP 运行时配置和环境。RMCP 客户端提供 stdio 与 Streamable HTTP 的初始化方法，再通过 `list_tools` 获得工具。Core 为采样步骤计算适用的 MCP 运行时视图。 [运行时配置](../../../codex-rs/core/src/session/mcp.rs#L83) · [步骤视图](../../../codex-rs/core/src/session/mcp.rs#L498) · [stdio](../../../codex-rs/rmcp-client/src/rmcp_client.rs#L577) · [HTTP 初始化](../../../codex-rs/rmcp-client/src/rmcp_client.rs#L654) · [工具发现](../../../codex-rs/rmcp-client/src/rmcp_client.rs#L818)
2. **筛选后再向模型提供。** Core 把适用的 MCP 工具加入工具视图，应用服务配置和插件条件。识别到显式技能时，技能可以声明需要的 MCP 依赖，运行时按配置和审批策略处理依赖。 [工具暴露](../../../codex-rs/core/src/mcp_tool_exposure.rs#L104) · [技能依赖](../../../codex-rs/core/src/mcp_skill_dependencies.rs#L40)
3. **按调用边界执行。** `handle_mcp_tool_call` 解析参数并执行审批分支。获得准入后向服务端发起调用，并处理结果的模型投影与事件输出。服务端的工具能力来自对端，远程动作依照调用策略和该服务自身的权限。 [调用入口](../../../codex-rs/core/src/mcp_tool_call.rs#L161) · [获准执行](../../../codex-rs/core/src/mcp_tool_call.rs#L485) · [结果清理](../../../codex-rs/core/src/mcp_tool_call.rs#L1103)

**设计亮点**。连接成功、模型可见和实际授权属于不同阶段。运行时可以为特定步骤暴露相应的工具，同时在每次调用时重新执行适用策略。 [工具可见性](../../../codex-rs/core/src/mcp_tool_exposure.rs#L133) · [调用审批](../../../codex-rs/core/src/mcp_tool_call.rs#L161)

## 同一个 MCP 工具经过三份数据结构

**连接和目录。** 可把 `McpBinding` 理解为本次步骤拿到的 MCP 连接、配置和目录。构建工具视图时，`append_mcp_tools` 从绑定拿到工具列表，用规范化工具名清理已经消失的 handler。普通 MCP 工具与 Apps 工具各有过滤条件。支持工具搜索时，可以把暴露方式设为 `Deferred`；缺少搜索能力时使用 `Direct`，让模型仍有发现入口。对工具较多的服务，这样可以控制直接展示 schema 的开销。[步骤字段](../../../codex-rs/core/src/session/step_context.rs#L62) · [清理和暴露策略](../../../codex-rs/core/src/mcp_tool_exposure.rs#L133) · [直接暴露测试](../../../codex-rs/core/src/mcp_tool_exposure_test.rs#L219)

**定义与缓存。** `McpHandlerCache` 可复用等价的工具定义。命中条件检查工具元数据、来源、输入 schema 大小约束和目录暴露设置。handler 缓存承载不可变描述；连接与授权跟随本次绑定和调用。这样大型 schema 与搜索索引有复用机会，同时当前 Apps 开关和策略仍能让先前缓存的工具退出模型可用集合。仓库测试覆盖先命中缓存再改变启用状态的情况。[缓存命中条件](../../../codex-rs/core/src/mcp_tool_exposure.rs#L172) · [缓存与策略测试](../../../codex-rs/core/src/mcp_tool_exposure_test.rs#L234)

**实际调用。** 当模型调用具体工具时，Core 解析参数，处理审批结果并构造 prepared call。在 `call_with_admission` 所持目录租约内，才应用相应的会话或持久批准决定。若审批期间目录发生变化，旧工具的审批和当前目录准入需要在同一调用边界内协调。收到结果后，Core 根据模型输入能力将无法消费的图像或音频块转换为说明文字，保留 `structured_content`、`is_error` 等字段，另有输出截断逻辑。[调用审批](../../../codex-rs/core/src/mcp_tool_call.rs#L294) · [目录租约内准入](../../../codex-rs/core/src/mcp_tool_call.rs#L546) · [结果投影](../../../codex-rs/core/src/mcp_tool_call.rs#L1103)

### 排查「明明连上了服务，模型却调不到工具」

依次查看三处。第一处是该步骤绑定能否列出目标工具；第二处是过滤和 `Direct / Deferred` 决策，延迟暴露时还需看模型是否先搜索到工具；第三处是该调用的审批和返回结果。模型看不到 schema、用户拒绝以及 MCP 返回 `is_error` 都可能表现为任务未完成，但发生的位置和可用诊断证据各不相同。[模型可见性测试](../../../codex-rs/core/src/mcp_tool_exposure_test.rs#L321) · [调用结果分类](../../../codex-rs/core/src/mcp_tool_call.rs#L1203)

[Skills](skills.md) · [工具调用](tools.md) · [返回总图](../agent-execution-flow-v2.md)
