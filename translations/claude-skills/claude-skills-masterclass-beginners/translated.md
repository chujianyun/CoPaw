原文链接：https://x.com/shruti_0810/status/2034631039575118325
候选标题：
- 30分钟上手Claude Skills：Anthropic官方指南精炼版
- 不看33页原文也能掌握：Claude Skills构建入门指南
- 从零构建你的第一个Skill：Anthropic官方指南精读
原标题：Claude Skills Masterclass for Beginners (full tutorial)
原作者：Shruti Codes (@shruti_0810)
译者：悟鸣
---

![配图](https://pbs.twimg.com/media/HDx0mgpaoAAhhNB.jpg)

Anthropic 刚刚发布了一份 33 页的 Claude Skills 构建指南。
我全文读完了，你不用读了。
以下是所有重要内容，提炼成面向零基础新手的教程，让你 30 分钟内构建出第一个 Skill。

## Skill 到底是什么？

Skill 就是一个文件夹。就这样。

文件夹里放的是指导 Claude 如何处理特定任务的指令。你教它一次，之后每次都管用。

不用每次都重新解释你的偏好。不用每次从头开始。不用再问"记得我之前说过的格式吗？"

你写一次，Claude 永远记得。

## 文件夹结构

每个 Skill 只需要一样东西：一个叫 SKILL.md 的文件。

这就是最低要求。一个完整的 Skill 文件夹长这样：

文件夹命名有讲究。SKILL.md 必须完全一致，大小写敏感，不能有变体。

文件夹名必须用 kebab-case。比如 *podcast-prep* 或 *client-onboarding*。不能有空格，不能有大写，不能有下划线。

## 三层系统

这是 Anthropic 做得巧妙的地方。

Skills 使用渐进式披露。不是把所有信息都塞进 Claude 的上下文（烧 token），而是分三层加载：

**第一层：YAML Frontmatter** 始终加载。告诉 Claude 什么时候使用这个 Skill。消耗 token 很少。

**第二层：SKILL.md 正文** 当 Claude 判断 Skill 有关联时加载。包含完整指令。

**第三层：链接文件** 只在需要时加载。参考文档、示例、详细规格说明。

这意味着你的 Skill 可以做得足够全面，而不会拖慢 Claude。

## 最重要的部分：描述字段

SKILL.md 顶部的 YAML frontmatter 决定一切。

最低配置是这样的：

描述字段决定了 Claude 是否加载你的 Skill，或者直接忽略它。

糟糕的描述：
- "帮助处理项目"（太模糊）
- "创建文档"（没有触发词）

好的描述：
- "管理 Linear 项目工作流，包括冲刺规划和任务创建。当用户提到 'sprint'、'Linear 任务' 或 '创建工单' 时使用。"
- "分析 Figma 设计文件并生成开发者交接文档。当用户上传 .fig 文件或要求 '设计规格' 时使用。"

看出区别了吗？好的描述告诉 Claude 两件事：做什么，以及什么时候用。

## 三个使用场景

Anthropic 确定了 Skills 最能发挥作用的三个场景：

**1. 文档和资产创建**

创建一致性的输出。报告、设计、代码、演示文稿。

核心技巧：把风格指南和模板直接嵌入 Skill。定稿前的质量检查清单。不需要外部工具。

**2. 工作流自动化**

需要以相同方式运行的多步骤流程。

核心技巧：带验证关卡的分步工作流。内置审查循环。常见结构的模板。

**3. MCP 增强**

如果你连接了 MCP 服务器（Notion、Linear、Slack 等），Skills 负责加一层智能。

Anthropic 用厨房做了个类比，我很喜欢：

MCP 给 Claude 提供厨房——工具、食材、设备。

Skills 给 Claude 提供食谱——如何创造价值的分步指令。

没有 Skills，用户连接了你的 MCP 然后问"然后呢？"有了 Skills，工作流自动激活。

## 写出好用的指令

写完 frontmatter 之后，用 markdown 写实际指令。Anthropic 的建议如下：

**具体且可执行：**

糟糕： "继续之前先验证数据。"

好： "运行 `python scripts/validate.py --input {filename}` 检查数据格式。如果验证失败，常见问题包括缺少必填字段和日期格式错误（使用 YYYY-MM-DD）。"

**使用渐进式披露：**

SKILL.md 聚焦核心指令。把详细文档移到 *references/* 文件夹并链接过去。

**包含错误处理：**

**引用打包的资源：**

## 测试你的 Skill

三件事要测：

**1. 触发**

你的 Skill 在该触发的时候加载了吗？不该触发的时候安静了吗？

用明显查询测试（"帮我规划这个 sprint"）和改写过的查询（"我需要创建项目任务"）。确保它不会在不相关话题上触发。

**2. 功能**

Skill 真的能用吗？API 调用成功了吗？边界情况处理了吗？

同一请求跑 3-5 次。对比输出的稳定性。

**3. 性能**

有 Skill 比没有 Skill 更好吗？

Anthropic 的基准：更少的澄清问题、更少的 API 调用失败、更少的 token 消耗。

## 最快的起步方式

还有 Claude Code。Anthropic 内置了一个 skill-creator Skill。在 Claude.ai 和 Claude Code 中都可以用。

直接说："帮我为 [你的使用场景] 构建一个 Skill"

它会：
- 生成带正确 frontmatter 的 SKILL.md
- 推荐触发词
- 标记常见问题
- 推荐测试用例

你可以在 15-30 分钟内构建并测试第一个可用的 Skill。

### 常见错误

**Skill 上传不了？** 你的文件名不是 SKILL.md（大小写敏感）。

**Skill 不触发？** 你的描述太模糊了。加上用户实际会说的具体短语。

**Skill 触发太频繁？** 加上负面触发词："不要用于简单数据探索。"

**指令没被遵守？** 指令太冗长或埋得太深了。把关键指令放在顶部。用 "## CRITICAL" 或 "## 重要" 这样的标题。

## 最重要的一点

大多数人都忽略了这点：

Skills 可以在 Claude.ai、Claude Code、Claude Coworker 和 API 上通用。

构建一次，部署到所有地方。

Skills 让你可以在 LLM 之上构建执行基础设施。

"写个更好的提示词就好了"的时代正在结束。Skills 是提示词变成系统的途径。

## 关键要点

- Skill 就是一个带 SKILL.md 文件的文件夹
- 描述字段决定 Claude 何时加载你的 Skill
- 使用渐进式披露：frontmatter → 指令 → 参考文件
- 三个使用场景：文档创建、工作流自动化、MCP 增强
- 测试触发、功能和性能
- 用 skill-creator 30 分钟内构建第一个 Skill

## 从这里开始

选一个你每周都重复的工作流。

问自己："我能教 Claude 做前 80% 吗？"

如果可以，这就是你的第一个 Skill。

今天就构建它。你再也不用重新解释那个工作流了。
