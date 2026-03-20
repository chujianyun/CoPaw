原文链接：https://x.com/trq212/status/2033949937936085378
候选标题：
1. Anthropic 总结了 Claude Code 做 Skills 的一整套经验，太值得抄了
2. Claude Code 团队怎么做 Skills：9 类技能、10 条经验，基本讲透了
3. 想把 Agent Skills 做好，这篇来自 Anthropic 的总结别错过
原标题：Lessons from Building Claude Code: How We Use Skills
原作者：Thariq
译者：悟鸣
---

# 从打造 Claude Code 的过程中，我们总结出的 Skills 使用经验

Skills 已经成了 Claude Code 里最常用的扩展点之一。

它足够灵活，制作门槛不高，分发起来也方便。

但问题也恰恰出在这里：因为太灵活了，反而让人更难判断什么才是"做得好"的 skill。

哪些类型的 skill 值得做？
一个好 skill 到底怎么写？
又该在什么时候把它分享给别人？

Anthropic 在 Claude Code 内部已经大规模使用 skills，活跃中的就有几百个。本文就是他们在用 skills 提升研发效率过程中，总结出来的一些经验。

## Skills 到底是什么？

如果你刚接触 skills，作者建议先去看官方文档，或者 Skilljar 上关于 Agent Skills 的课程。本文默认你已经对 skills 有一些基础了解。

大家对 skill 最常见的误解之一，是把它理解成"不过就是 Markdown 文件"。

但真正有意思的地方恰恰在于：**skill 不是单个文本文件，而是一个文件夹。**

这个文件夹里可以放：
- scripts
- assets
- data
- 其他辅助文件

而 Agent 可以发现、探索、读取、操作这些内容。

在 Claude Code 里，skills 还有很多配置能力，比如可以注册动态 hooks。

Anthropic 发现，那些最有意思、最有价值的 skills，往往都不是只写一份 `SKILL.md` 就结束了，而是会把配置能力和目录结构一起用活。

# Skills 的类型

![Skills 类型概览](https://pbs.twimg.com/media/HDlvMmubEAIzF-N.jpg)

他们把内部 skills 盘了一遍之后，发现这些 skill 大致会收敛到几个反复出现的类别。

最好的 skill，通常会很清晰地落在某一类里；而那些让人看不懂的 skill，反而经常跨了好几类，边界很模糊。

这不是一份绝对标准的分类，但很适合拿来反过来检查：**你的团队内部是不是还缺哪一类 skill。**

## 1. 库与 API 参考类

这类 skill 的作用，是告诉 Claude 怎么正确使用某个库、CLI 或 SDK。

它可以服务于：
- 内部库
- 常见开源库
- Claude Code 容易用错的工具链

这类 skill 往往会带上一整套参考代码片段，以及一份"常见坑点"清单，提醒 Claude 在写脚本时避开这些坑。

例子：
- `billing-lib`：内部计费库的边界情况、坑点、注意事项
- `internal-platform-cli`：内部 CLI 包装器的所有子命令，以及各自适用场景
- `frontend-design`：让 Claude 更懂你们的设计系统

## 2. 产品验证类

这类 skill 用来描述：**怎么验证你的代码真的跑对了。**

它经常会和外部工具配合，比如：
- Playwright
- tmux
- 其他测试或交互工具

Anthropic 很强调这一类，因为验证 skill 对保证 Claude 输出正确非常有用。甚至值得专门让一个工程师花一周时间，把验证 skill 打磨得特别好。

他们举的思路也很实在，比如：
- 让 Claude 录一段视频，方便你回看它到底测了什么
- 在每个步骤上加程序化断言，检查状态是否符合预期
- 把这些能力写进 skill 附带的脚本里

例子：
- `signup-flow-driver`：在无头浏览器中跑注册 → 邮箱验证 → onboarding，并在每一步挂断言
- `checkout-verifier`：驱动结账界面，用 Stripe 测试卡验证发票状态是否正确
- `tmux-cli-driver`：适合需要 TTY 的交互式 CLI 测试

## 3. 数据获取与分析类

这类 skill 负责连接你的数据系统和监控系统。

它可能会包含：
- 带凭证的数据拉取库
- 特定 dashboard 的 id
- 常用查询路径
- 一些问题到数据面板的映射方式

例子：
- `funnel-query`：告诉 Claude 要连接哪些事件，才能看完整的 signup → activation → paid 漏斗，以及哪个表里有标准 `user_id`
- `cohort-compare`：比较两个 cohort 的留存或转化，标记统计显著差异，并附上分群定义
- `grafana`：保存 datasource UID、集群名、问题到 dashboard 的映射表

## 4. 业务流程与团队自动化类

这类 skill 会把重复性的工作流压成"一条命令"来执行。

它们通常指令本身不算太复杂，但可能会依赖其他 skills 或 MCP。

对于这类 skill，Anthropic 提到一个很有意思的点：**把历史执行结果存成日志文件，会帮助模型保持一致性，并对之前的执行结果做反思。**

例子：
- `standup-post`：汇总工单系统、GitHub 活动、之前的 Slack 内容，生成 standup，只输出变化部分
- `create-<ticket-system>-ticket`：强制字段 schema 正确，并串上后续动作，比如提醒 reviewer、把链接发到 Slack
- `weekly-recap`：把 merged PR、已关闭工单、发布记录汇总成一篇周报

## 5. 代码脚手架与模板类

这类 skill 用来生成代码库里某类固定框架的样板代码。

它可以和脚本组合起来用。特别是在那些包含自然语言要求、没法完全靠纯代码模板表达的场景里，这类 skill 很有价值。

例子：
- `new-<framework>-workflow`：按你们自己的注解和约定，生成新的 service / workflow / handler
- `new-migration`：附带迁移模板和常见坑点
- `create-app`：生成一个预先接好认证、日志、部署配置的内部应用

## 6. 代码质量与 Review 类

这类 skill 用来在组织内部强制执行代码质量标准，并辅助做 code review。

它们可以接入确定性的脚本或工具，以获得更高的鲁棒性。

这类 skill 甚至可以作为 hook 自动执行，或者集成进 GitHub Action。

例子：
- `adversarial-review`：拉起一个"新鲜视角"的 subagent 来挑刺，修完继续迭代，直到问题只剩细枝末节
- `code-style`：强制执行某些 Claude 默认并不擅长遵守的代码风格
- `testing-practices`：告诉 Claude 测试应该怎么写、该测什么

## 7. CI/CD 与部署类

这类 skill 帮你在代码库里处理拉代码、推代码、部署上线等动作。

它们也可能引用别的 skill 来补数据。

例子：
- `babysit-pr`：盯着 PR，重试脆弱 CI，解决冲突，最后开 auto-merge
- `deploy-<service>`：构建 → 冒烟测试 → 灰度放量 → 对比错误率 → 回归时自动回滚
- `cherry-pick-prod`：建隔离 worktree，执行 cherry-pick，解决冲突，再按模板发 PR

## 8. Runbook 类

这类 skill 接收一个"症状"，比如：
- Slack 讨论串
- 告警
- 错误签名

然后串起多工具调查流程，最后输出一份结构化报告。

例子：
- `<service>-debugging`：把症状映射到工具、查询模式和高流量服务排查路径
- `oncall-runner`：拿告警，查常见嫌疑点，再输出调查结果
- `log-correlator`：给一个 request ID，从所有可能接触它的系统里把对应日志拉出来

## 9. 基础设施运维类

这类 skill 负责执行例行维护和运维流程。

其中有些动作带破坏性，所以特别适合加护栏。

它们的价值，在于让工程师在关键操作时更容易遵守最佳实践。

例子：
- `<resource>-orphans`：查孤儿 pod / volume，发到 Slack，等待冷静期，用户确认后再做级联清理
- `dependency-management`：团队内部的依赖审批工作流
- `cost-investigation`：分析"为什么本月存储 / 出网账单突然涨了"，并附上相关 bucket 和查询模式

# 做 Skills 的一些经验

![做 Skills 的经验](https://pbs.twimg.com/media/HDoKg58bEAAL1bw.jpg)

知道要做哪类 skill 之后，下一个问题就是：**那到底该怎么写？**

下面这些，是 Anthropic 觉得最有用的一些最佳实践和小技巧。

他们最近还发布了 Skill Creator，专门帮助大家在 Claude Code 里更容易地创建 skill。

## 不要写显而易见的话

Claude Code 本来就对你的代码库知道很多，Claude 本身对编码也知道很多，而且自带一堆默认判断。

所以如果你的 skill 主要是"知识型"的，重点应该放在那些**能把 Claude 从默认思路里拉出来的信息**上，而不是重复常识。

文中的 `frontend-design` skill 就是一个典型例子。它是 Anthropic 的工程师和用户一起反复迭代出来的，目的是提升 Claude 的设计审美，避免它总是落回 Inter 字体、紫色渐变这种"经典 AI 审美套路"。

## 一定要有 Gotchas 区域

![Gotchas 示例](https://pbs.twimg.com/media/HDlwEG1bEAUdmcV.jpg)

任何一个 skill 里，信号最强的内容，往往就是 **Gotchas（坑点）** 这一节。

这些坑点应该从 Claude 在使用 skill 过程中经常踩到的失败点里慢慢积累出来。

理想状态下，skill 不是写完就完，而是会随着使用不断更新，把新坑继续补进去。

## 用好文件系统和渐进式披露

![渐进式披露](https://pbs.twimg.com/media/HDlwhSjbEAIJSc9.jpg)

前面说过，skill 是一个文件夹，不只是一个 Markdown 文件。

所以你应该把整个文件系统都当成一种**上下文工程（context engineering）+ 渐进式披露（progressive disclosure）** 的手段。

你只需要告诉 Claude 这个 skill 里有哪些文件，它会在合适的时候自己去读。

最简单的渐进式披露方式，就是把细节拆到别的 Markdown 文件里。

比如：
- 详细函数签名和用法，拆到 `references/api.md`
- 如果最终输出是 Markdown 文档，就把模板放到 `assets/`
- 再加上 `references/`、`scripts/`、`examples/` 等目录

这样 Claude 做事会更高效，也不会一开始就把所有细节全塞进上下文。

## 不要把 Claude 绑死在死板流程里

![避免死板流程](https://pbs.twimg.com/media/HDlwurvbEAM5ZNu.jpg)

Claude 通常会尽量遵守你的指令。但正因为 skill 很容易复用，所以你要特别小心：**不要把指令写得过于死板。**

你应该给 Claude 足够的信息，但也要留出一定弹性，让它能根据实际情况做调整。

## 提前想清楚初始化问题

![初始化配置](https://pbs.twimg.com/media/HDlw1mYbEAY-Bul.jpg)

有些 skill 在第一次使用时，需要先从用户那里拿一些配置上下文。

比如，如果你要做一个把 standup 发到 Slack 的 skill，Claude 可能得先问清楚：发到哪个频道？

一个比较好的模式，是把这些配置信息存在 skill 目录里的 `config.json` 中。如果配置还没准备好，agent 就主动向用户提问。

如果你想让 agent 展示结构化、多选式问题，还可以让 Claude 调用 `AskUserQuestion` 工具。

## description 字段是写给模型看的

![Description 字段说明](https://pbs.twimg.com/media/HDlw5ULbEAQOqtJ.jpg)

Claude Code 启动 session 时，会把所有可用 skill 的 description 列成一个清单。

Claude 就是靠扫这个清单，来判断"这个请求要不要触发某个 skill"。

所以，description 不是摘要，不是对人类看的简介，而是：**告诉模型"什么时候该触发这个 skill"。**

这点太关键了。

## 记忆与数据存储

![记忆与存储](https://pbs.twimg.com/media/HDoImh1bEAU-mMI.jpg)

有些 skill 可以通过内部存数据的方式，带上一点"记忆"。

这个数据可以很简单，比如：
- append-only 文本日志
- JSON 文件

也可以复杂一点，比如 SQLite 数据库。

例如，一个 `standup-post` skill 可以保存一个 `standups.log`，记录每次发过什么。这样下次运行时，Claude 读一眼历史，就知道和昨天相比变了什么。

不过有一个坑需要注意：**skill 目录中的数据，在你升级 skill 时可能会被删掉。**

所以 Anthropic 的建议是：这类数据别存在 skill 目录本身，而是存在稳定目录里。当前他们提供了 `${CLAUDE_PLUGIN_DATA}` 这个每个插件独立的稳定目录。

## 存脚本、给代码，比纯文字更强

![脚本与代码](https://pbs.twimg.com/media/HDlxbtkbkAAOse7.jpg)

你能给 Claude 的最强工具之一，其实就是代码本身。

如果你给 Claude 一套脚本和库，它就可以把更多轮次花在"组合这些能力、决定下一步做什么"上，而不是反复重建样板代码。

比如在一个数据科学 skill 里，你可以先放一组从事件源拉数据的函数库。这样 Claude 面对"周二到底发生了什么"这类问题时，就能临时生成脚本，把这些能力拼起来做更复杂的分析。

![代码示例](https://pbs.twimg.com/media/HDlxfEIb0AA2E7l.jpg)

## 按需激活 Hooks

Skill 还可以带上 hooks，而且这些 hooks 只会在 skill 被调用时激活，并持续整个 session。

这特别适合那些：
- 平时不想一直开着
- 但在特定场景下特别有用
- 而且更偏"强约束"的 hooks

文中给了两个例子：

- `/careful`：通过 `PreToolUse` 拦截 Bash，阻止 `rm -rf`、`DROP TABLE`、`force-push`、`kubectl delete` 之类危险操作。只有你明确知道在碰生产环境时才该开，不然平时会把人烦死。
- `/freeze`：阻止对指定目录之外的任何 Edit / Write。适合调试时只想加日志，不想顺手把别的代码也"修"了。

# Skills 的分发

Skills 一个很大的价值，就是能在团队里共享。

大致有两种分发方式：

- 把 skill 跟代码仓一起提交，放到 `./.claude/skills`
- 做成插件，放进 Claude Code 的插件市场里，让用户自行安装

如果团队比较小，仓库也不多，直接随 repo 分发通常够用。

但 repo 里每多一个 skill，模型上下文也会多一点负担。随着规模变大，内部插件市场会更适合，因为它能让团队成员按需安装需要的 skill。

## 怎么管理一个 Skill Marketplace

哪些 skill 应该进市场？大家又该怎么提交？

Anthropic 目前并没有一个中央团队来拍板，而是更偏"自然生长"：

- 如果你做了一个 skill，想让大家试用
- 先把它放进 GitHub 的 sandbox 目录
- 再把链接丢到 Slack 或其他论坛里
- 等这个 skill 有了一定 traction，再由 skill owner 决定是否提 PR，把它移进正式 marketplace

这里作者专门提醒了一句：**坏 skill 和重复 skill 其实很容易做出来。**

所以，在正式发布前，一定得有某种筛选和治理机制。

## Skills 之间可以组合

你可能会想做一些相互依赖的 skill。

比如：
- 一个 skill 负责上传文件
- 另一个 skill 负责生成 CSV 后再调用前者完成上传

虽然 marketplace 和 skills 目前还没有原生的依赖管理，但一个简单可行的方式是：**直接在 skill 里引用别的 skill 名字。**

只要这些 skill 已经安装，模型就会自己调用它们。

## 怎么衡量 skill 效果

Anthropic 在公司内部，是通过 `PreToolUse` hook 来记录 skill 的使用情况。

这样他们就能看见：
- 哪些 skill 很受欢迎
- 哪些 skill 触发率低于预期
- 哪些 skill 可能写了但没被真正用起来

# 结语

Skills 是 Agent 非常强、非常灵活的一种工具形态。

但这个方向还很早，大家其实都还在摸索怎样把它用到最好。

所以别把这篇文章当成一本盖棺定论的教科书，它更像一包特别有用的经验碎片。

真正理解 skills 的最好方式，还是：
- 先开始做
- 边做边试
- 看什么适合你

Anthropic 里很多好用的 skill，最开始其实都只是几行内容和一个 gotcha。后来随着 Claude 不断撞上新的边界情况，大家再持续往里补，才慢慢变得更好。

如果你也在认真做 skills，这篇很值得反复翻。

---

**摘要：**
这篇文章给出的价值，不在于解释"skill 是什么"，而在于把 Anthropic 内部怎么做 skill 这套经验直接摊开了：他们把 skill 分成 9 类，强调 gotchas、渐进式披露、脚本化、按需 hooks、marketplace 分发和 usage logging 等关键实践。对正在做 Agent Skills、上下文工程、工作流自动化的人来说，这篇几乎就是一份很接地气的实战备忘录。
