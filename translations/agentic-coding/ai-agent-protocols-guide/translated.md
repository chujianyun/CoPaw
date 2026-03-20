原文链接：https://developers.googleblog.com/developers-guide-to-ai-agent-protocols/
候选标题：
1. 一文讲透 6 大 AI Agent 协议：MCP、A2A、UCP、AP2、A2UI、AG-UI
2. Google 最新长文：开发 AI Agent，到底该懂哪些协议
3. 从 MCP 到 AG-UI，开发者该怎么搭出一个真正能干活的 Agent
原标题：Developer’s Guide to AI Agent Protocols
原作者：Alan Ho and Eve Liguori
译者：悟鸣
摘要：这篇文章用一个餐厅供应链 Agent 的例子，串起了 MCP、A2A、UCP、AP2、A2UI 和 AG-UI 六种协议，讲清楚它们分别解决数据接入、多 Agent 协作、交易下单、支付授权、界面生成和前端流式交互这些问题。
---

# AI Agent 协议开发者指南

- Facebook
- Twitter
- LinkedIn
- Mail

![agent_protocol_banner](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/agent_protocol_banner.original.png)

现在 AI Agent 开发领域里，各种缩写已经多到有点劝退：MCP、A2A、UCP、AP2、A2UI、AG-UI，这还只是其中一部分。

如果你看着这一串协议，感觉像在面对一堵“标准之墙”，那很正常，你不是一个人。为了让你真正看懂这些协议有什么价值，我们会用一个具体案例来演示：它们分别能帮你省掉哪些为每个工具、每个 API、每个前端组件单独写接入代码的麻烦事。

这篇文章会用 Agent Development Kit（ADK）来构建一个餐厅供应链 Agent。这个场景很适合拿来做测试，因为给餐厅采购批发食材，本身就要处理很多环节：查库存数据库、和远端供应商 Agent 通信、执行安全交易、再把结果渲染成可交互的仪表盘。

我们会从一个“全靠大模型瞎猜”的裸 LLM 开始，然后一个协议一个协议往上加，直到它真的能查真实库存、找专业 Agent 报价、下单、授权支付，还能生成可交互、支持流式输出的界面。

### 1. 模型上下文协议（Model Context Protocol，MCP）

先看做 Agent 时最先撞上的那堵墙：怎么把 Agent 接到你的系统和数据上。

如果你的厨房经理 Agent 需要查库存，或者给供应商发邮件，传统做法通常是：你得针对那个 API 手写一套接入代码。一个服务如果有十几个接口，你就得写并维护十几个自定义工具。

MCP 把这类脏活累活标准化了。它提供了一种统一的连接模式，可以对接数百个服务器。服务器会主动声明自己有哪些工具，Agent 可以自动发现这些工具。更关键的是，这些 MCP Server 通常由对应系统的开发团队自己维护，所以 Agent 拿到的总是最新工具定义，你不用自己反复写和更新接入代码。

![diagram-1-mcp](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/diagram-1-mcp.original.png)

ADK 为此提供了一等支持，也就是 `McpToolset`。这样一来，我们的厨房经理 Agent 不需要从零开始手写一堆 API 请求，就能通过 MCP Toolbox for Databases 读取真实的 PostgreSQL 数据库，通过 Notion MCP 查菜谱，通过 Mailgun MCP 给供应商发邮件。

你也可以去 ADK 里浏览完整的 MCP 集成生态，看看现在已经有哪些可直接使用的能力。

### 2. Agent2Agent 协议（A2A）

有了 MCP 负责数据接入后，下一个问题就是专业能力。

你的厨房经理 Agent 也许能查库存，但它并不知道今天的批发价、供应商的质量评级，或者各家的配送窗口。这些信息往往掌握在不同的远端 Agent 手里。这些 Agent 可能由不同团队开发，基于不同框架，跑在不同服务器上。有时候，原始数据甚至不会直接通过 API 暴露，而是只能通过 Agent 形式提供。

如果没有统一协议，你就得为每一个远端 Agent 写和维护一套自定义接入代码，而且远端 Agent 一改，你这边就得重新部署。

A2A（Agent2Agent）协议就是为了解决这个问题。它规定了 Agent 之间如何发现彼此、如何通信。每个 A2A Agent 都会在一个众所周知的 URL 上发布一张 Agent Card，也就是 `/.well-known/agent-card.json`。这张卡片会描述它的名字、能力和服务端点。完整规范可以参考 A2A 官方文档。

![diagram-2-a2a](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/diagram-2-a2a.original.png)

我们的厨房经理 Agent 会去拉取这些 Agent Card，了解每个远端 Agent 擅长什么，然后在运行时把问题路由给合适的对象。这样一来，要增加一个新的远端 Agent，只需要多加一个 URL，不需要手动改代码，也不需要重新部署。

在 ADK 里，`RemoteA2aAgent` 每轮会路由到一个远端 Agent。如果一个请求要同时涉及多个远端 Agent，比如一次性同时查价格、质量和配送，你可以直接使用 `a2a-sdk`，这也是本文示例采用的方式。

如果你想直观看看发现与通信流程，可以试试 A2A 的示例项目。

### 3. 通用商业协议（Universal Commerce Protocol，UCP）

现在，你的 Agent 已经能发现供应商，也能拿到报价了。

但真到下单的时候，麻烦又来了：每个供应商的 API 都不一样。如果你的 Agent 需要从 5 家批发商采购食材，那你就得接 5 套不同的下单流程。

UCP 把购物流程标准化成了一组模块化能力，通过强类型的请求和响应 Schema，保证不管底层传输方式是什么，对上层来说模式都一致。换句话说，你不再需要针对每个供应商单独做一套定制接入，Agent 可以通过统一模式与它们交互。

这个统一性在不同连接方式下都成立，不管底层是 REST、MCP、A2A，还是面向浏览器流程的 Embedded Protocols（EP）。

![diagram-3-ucp](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/diagram-3-ucp.original.png)

我们的厨房经理 Agent 可以用和 A2A 类似的众所周知 URL 模式，也就是 `/.well-known/ucp`，去发现某个供应商的商品目录；接着构造一个强类型的结账请求，完成整笔订单。

另外，UCP 也支持标准 REST API，所以它能很好兼容你项目里现有的 HTTP 客户端，不需要绑定某个私有 SDK。

UCP 的 samples 仓库里有一个基于 ADK 的 AI 购物助手示例，把 UCP 和 A2A 组合起来，打通了完整的购物工作流。

### 4. Agent Payments Protocol（AP2）

上一节里，厨房经理 Agent 已经具备下单能力了。

但还有个关键问题：这笔钱是谁批准花的？额度限制是什么？允许给哪些商家付款？授权什么时候失效？

AP2 补上的正是这一层。它通过强类型的 mandate（授权凭据），提供不可抵赖的意图证明，并且能在每一笔交易上施加可配置的约束。

UCP 负责的是“买什么、向谁买”；AP2 负责的是“这笔采购是谁批准的”，以及提供完整的审计链路。两者是配合关系：AP2 作为扩展接到 UCP 里，在结账流程中加入带密码学证明的授权机制。

这样一来，交易就不再是不可控的。你可以先为 Agent 设置 guardrails，也就是行为边界。比如，用 `IntentMandate` 指定允许合作的商家，并设置一个自动审批的消费上限。然后 Agent 会生成一个绑定到具体购物车和金额的 `PaymentMandate`。如果订单金额超出上限，这个 mandate 会保持未签名状态，直到经理明确批准。最后，`PaymentReceipt` 用来补完整个审计闭环。

![diagram-4-ap2](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/diagram-4-ap2.original.png)

文中的代码片段直接使用了官方仓库里的真实 AP2 类型，演示完整授权流程：从意图、到已签名授权、再到最终回执。

目前 AP2 还是 v0.1，它的类型以独立包的形式提供，还没有内置进 ADK 核心。你可以去 AP2 仓库查看协议定义和参考实现。

### 5. Agent-to-User Interface 协议（A2UI）

走到这里，厨房经理 Agent 已经能查库存、拿报价、下单、做支付授权。

但现在有个体验问题：所有结果都只能以纯文本返回，而很多时候，文本根本不够用。比如要展示库存看板、订单表单，或者供应商对比面板，按传统方式你往往得为每种需求单独开发前端组件。每来一个新 UI 需求，就多一段要写、要维护的前端代码。

A2UI 就是用来解决这个问题的。它允许 Agent 基于一组固定组件目录，动态组合出新的界面布局。它采用声明式 JSON 格式，底层只有 18 种安全组件原语，比如行、列、文本输入框等。

![diagram-5-a2ui](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/diagram-5-a2ui.original.png)

A2UI 把“界面结构”和“底层数据”拆开了。Agent 会先发送一组扁平的组件列表，这些组件通过 ID 互相引用；然后再单独发送一份数据载荷。客户端侧的渲染器再把这份 JSON 转成本地 UI，可以接到 Lit、Flutter 或 Angular 这样的框架里。

这样，Agent 就能根据不同请求，在同样的 18 种基础组件上动态拼出完全不同的界面。文章里的例子是：同一个 Agent，面对 3 个不同提示词，分别生成了库存清单、订单表单和供应商对比卡片，底层都只是由 `CheckBox`、`TextField`、`DateTimeInput`、`Card` 这些组件拼出来的，不需要额外写新的前端代码。

![widgets-a2ui](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/widgets-a2ui.original.png)

开发阶段，ADK 自带的 Web 界面，也就是 `adk web`，可以原生渲染 A2UI 组件。这样你就能直接测试 Agent 的 UI 输出，而不用先自己搭一个定制渲染器。

如果你想看更多组件模式，可以去看 A2UI 的 samples，或者直接试试 A2UI Widget Builder，用交互方式拼界面。

### 6. Agent-User Interaction 协议（AG-UI）

传统 REST API 是一次请求、一次响应，结束就结束。

但 Agent 不一样。它会增量流式输出文本，会在回复中途调用工具，有时还会暂停，等人类输入。也正因为这样，把 Agent 接到前端，比接一个普通 API 要麻烦得多。

当然，这事你也可以自己做。ADK 提供了原生的 `/run_sse` 端点，能直接流式返回事件。前端只需要几十行代码，就足以解析这些流并渲染工具调用。

但问题在于，这种解析代码本质上就是样板代码，而且事件格式一变，你就得跟着改。

AG-UI 解决的就是这部分重复劳动。它可以看作一层中间件，负责把底层框架产生的原始事件翻译成标准化的 SSE 事件流。这样，前端只需要监听像 `TEXT_MESSAGE_CONTENT`、`TOOL_CALL_START` 这样的强类型事件，而不必关心底层到底是哪种 Agent 框架发出来的。

![diagram-6-ag-ui](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/diagram-6-ag-ui.original.png)

要把我们的厨房经理 Agent 变成一个 AG-UI 的流式端点，只需要用 `ag_ui_adk` 包把它包起来，再挂到一个 FastAPI 应用上。

如果你想看更多流式交互模式，可以去看看 AG-UI 的示例。

## 全部串起来后，Agent 是怎么工作的

当这 6 种协议都接进来之后，一开始那个只会“凭空胡说”的裸 LLM，就变成了一个已经很能干的 Agent：它能查真实库存、发现供应商、下订单、做支付授权，还能把结果以交互式面板实时流到前端。

下面是用户发出一个会触发这整套能力的请求时，系统内部发生的事情：

![kichen manager agent_overall](https://storage.googleapis.com/gweb-developer-goog-blog-assets/images/kichen_manager_agent_overall.original.png)

Agent 会在请求的不同阶段调用不同协议：

### 阶段 1：收集信息

- 先看库存里还有什么。MCP 查询库存数据库，检查三文鱼库存（`check_inventory`）。
- 库存不够，那当前市场价是多少？A2A 去查询远端的价格 Agent 和质量 Agent（`ask_agent`）。

### 阶段 2：完成交易

- 价格合适，那就下单。UCP 向 Example Wholesale 发送结账请求（`place_order`）。
- 但这笔钱是谁批的？AP2 会在设定好的 guardrails 范围内，用支付授权凭据保护这笔订单（`authorize_payment`）。

### 阶段 3：呈现结果

- 现在把结果展示给用户。A2UI 会根据结果动态拼出交互组件。
- 再把整个过程流式推到前端。AG-UI 会把工具调用和文本响应实时发出去。

很抱歉，你的浏览器不支持此视频播放。

6 个协议，各自解决一个不同问题，通过同一个 Agent 协同工作。

## 使用这些协议时的几点建议

### 先搞清楚每个协议到底解决什么问题

MCP 负责把 Agent 接到工具和数据上。
A2A 负责把 Agent 接到别的 Agent 上。
UCP 负责把商业交易流程标准化。
AP2 负责支付授权。
A2UI 定义“渲染什么”。
AG-UI 定义“怎么流出去”。

把这些边界想清楚，你的系统架构才不会糊成一团。

### 按需引入，不要一上来全装满

你不需要第一天就把 6 个协议全接上。大多数 Agent 一开始都只是先用 MCP 打通数据访问。等需求继续长出来，比如多 Agent 协作、交易、支付、复杂 UI、流式交互，再按问题去接对应协议就行。

### 不要从零硬造轮子

在基于某个协议开工之前，先看看有没有 ADK 集成、官方 SDK 和示例代码。这些协议发展还很快，官方工具往往已经帮你处理掉很多你根本不想自己重写的细节。

### 尽早拥抱标准

这些协议现在仍在演进，但它们建立起来的模式已经很值得提前采用，比如通过 well-known URL 做发现、使用强类型请求/响应 Schema、采用标准事件流。

越早遵循这些模式，你的 Agent 就越容易接入不断扩张的工具、服务和其他 Agent 生态。

## 现在就开始

这篇文章里的所有代码示例都使用了 ADK。你可以先搭出自己的第一个 Agent，把它接到一个 MCP Server 上，再从那里逐步加入其他协议。

也可以去看 ADK Integrations，看看已经有哪些工具和服务能直接拿来用。文中也已经穿插给出了每种协议的文档和示例链接。

很期待看到你能做出什么。