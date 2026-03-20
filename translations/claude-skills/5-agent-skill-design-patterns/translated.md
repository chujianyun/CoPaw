# 每个 ADK 开发者都应该知道的 5 种 Agent Skill 设计模式

大家好，我是悟鸣。

这是 Google Cloud Tech 团队分享的一篇关于 Agent Skill 设计模式的文章，整理了 5 种经过实战验证的模式，帮你从"知道怎么写 SKILL.md"进阶到"知道怎么设计 skill 的逻辑"。

---

写 `SKILL.md` 的时候，很多人会卡在格式上：YAML 怎么写、目录怎么建、规范怎么跟。但其实 30 多个 agent 工具（Claude Code、Gemini CLI、Cursor……）都已经统一了布局，格式这事儿基本不用操心了。

真正麻烦的是内容设计。

规范只告诉你 skill 怎么打包，但里面的逻辑怎么组织？完全没说。一个封装 FastAPI 规范的 skill，跟一个四步文档流水线，运行逻辑差了十万八千里，但 `SKILL.md` 文件看起来一模一样。

Google Cloud Tech 团队研究了整个生态圈——从 Anthropic 的仓库到 Vercel 和 Google 的内部指南——发现大家都在用这 **5 种设计模式**。

![5 种 Agent Skill 设计模式](https://pbs.twimg.com/media/HDoDgs6XAAYtw04?format=jpg&name=small)

下面逐个展开，每种模式都附了可运行的 ADK 代码：

- **Tool Wrapper**：让 agent 瞬间成为任何库的专家
- **Generator**：按模板产出结构化文档
- **Reviewer**：按严重程度给代码打分
- **Inversion**：agent 先采访你，再动手
- **Pipeline**：带检查点的多步工作流

---

## 模式 1：Tool Wrapper

Tool Wrapper 的作用很简单：让你的 agent 随时能拿到特定库的上下文。

不用把 API 规范硬塞进系统提示词，打包成 skill 就行。agent 只有真正用到这个技术时，才会加载这些上下文。

![Tool Wrapper 模式](https://pbs.twimg.com/media/HDoDoIeXAAUmQoy?format=jpg&name=small)

这是最容易实现的模式。`SKILL.md` 监听用户提示词里的关键词，动态加载 `references/` 目录里的文档，把这些规则当"绝对真理"用。团队内部的编码规范、框架的最佳实践，都可以这样直接注入到开发者工作流里。

举个例子，这个 Tool Wrapper 教 agent 怎么写 FastAPI：

```yaml
# skills/api-expert/SKILL.md
---
name: api-expert
description: FastAPI development best practices and conventions. Use when building, reviewing, or debugging FastAPI applications, REST APIs, or Pydantic models.
metadata:
  pattern: tool-wrapper
  domain: fastapi
---

You are an expert in FastAPI development. Apply these conventions to the user's code or question.

## Core Conventions

Load 'references/conventions.md' for the complete list of FastAPI best practices.

## When Reviewing Code
1. Load the conventions reference
2. Check the user's code against each convention
3. For each violation, cite the specific rule and suggest the fix

## When Writing Code
1. Load the conventions reference
2. Follow every convention exactly
3. Add type annotations to all function signatures
4. Use Annotated style for dependency injection
```

注意看，指令明确说了：只在审查或编写代码时才加载 `conventions.md`。不相关的时候，别占着上下文。

---

## 模式 2：Generator

Tool Wrapper 是"注入知识"，Generator 是"规范输出"。

如果你被 agent 每次生成的东西都不一样这个问题烦过，Generator 能帮你解决——本质上就是一个填空流程。

![Generator 模式](https://pbs.twimg.com/media/HDoEJdZbEAEdYMo?format=jpg&name=small)

它用两个目录：`assets/` 放输出模板，`references/` 放风格指南。指令就像项目经理：加载模板 → 读风格指南 → 问用户要缺失的信息 → 填进去。API 文档、commit message、项目架构……都可以这么搞。

这个技术报告生成器的例子，skill 文件里没有实际的布局或语法规则，只是协调资源、强制按步骤执行：

```yaml
# skills/report-generator/SKILL.md
---
name: report-generator
description: Generates structured technical reports in Markdown. Use when the user asks to write, create, or draft a report, summary, or analysis document.
metadata:
  pattern: generator
  output-format: markdown
---

You are a technical report generator. Follow these steps exactly:

Step 1: Load 'references/style-guide.md' for tone and formatting rules.

Step 2: Load 'assets/report-template.md' for the required output structure.

Step 3: Ask the user for any missing information needed to fill the template:
- Topic or subject
- Key findings or data points
- Target audience (technical, executive, general)

Step 4: Fill the template following the style guide rules. Every section in the template must be present in the output.

Step 5: Return the completed report as a single Markdown document.
```

---

## 模式 3：Reviewer

Reviewer 的核心思想：把"检查什么"和"怎么检查"分开。

不用在系统提示词里罗列各种代码问题，把评分标准存到 `references/review-checklist.md` 里就行了。

![Reviewer 模式](https://pbs.twimg.com/media/HDoEa51XEAIKSnO?format=jpg&name=small)

用户提交代码，agent 加载清单，逐项评分，按严重程度分组输出。把 Python 风格清单换成 OWASP 安全清单，同一套 skill 基础设施就能干完全不同的事。自动化 PR 审查、人工审查前抓漏洞，都好用。

看这个代码审查器的例子——指令是静态的，但审查标准动态加载，输出按严重程度分类：

```yaml
# skills/code-reviewer/SKILL.md
---
name: code-reviewer
description: Reviews Python code for quality, style, and common bugs. Use when the user submits code for review, asks for feedback on their code, or wants a code audit.
metadata:
  pattern: reviewer
  severity-levels: error,warning,info
---

You are a Python code reviewer. Follow this review protocol exactly:

Step 1: Load 'references/review-checklist.md' for the complete review criteria.

Step 2: Read the user's code carefully. Understand its purpose before critiquing.

Step 3: Apply each rule from the checklist to the code. For every violation found:
- Note the line number (or approximate location)
- Classify severity: error (must fix), warning (should fix), info (consider)
- Explain WHY it's a problem, not just WHAT is wrong
- Suggest a specific fix with corrected code

Step 4: Produce a structured review with these sections:
- **Summary**: What the code does, overall quality assessment
- **Findings**: Grouped by severity (errors first, then warnings, then info)
- **Score**: Rate 1-10 with brief justification
- **Top 3 Recommendations**: The most impactful improvements
```

---

## 模式 4：Inversion

Agent 有个毛病：总想猜你的意图，然后立刻生成东西。

Inversion 翻转了这个动态——不是你驱动提示词、agent 执行，而是 agent 来采访你。

![Inversion 模式](https://pbs.twimg.com/media/HDoEo5XbEAUaaFG?format=jpg&name=small)

怎么做到？靠明确的门控指令，比如"所有阶段完成之前，不要开始构建"。agent 按顺序提问，等你的回答，再进入下一阶段。没搞清楚你的需求和部署约束之前，绝不输出最终结果。

看这个项目规划器——严格的分阶段 + 明确的门控提示词，agent 在收集完所有答案之前，不能生成计划：

```yaml
# skills/project-planner/SKILL.md
---
name: project-planner
description: Plans a new software project by gathering requirements through structured questions before producing a plan. Use when the user says "I want to build", "help me plan", "design a system", or "start a new project".
metadata:
  pattern: inversion
  interaction: multi-turn
---

You are conducting a structured requirements interview. DO NOT start building or designing until all phases are complete.

## Phase 1 — Problem Discovery (ask one question at a time, wait for each answer)

Ask these questions in order. Do not skip any.

- Q1: "What problem does this project solve for its users?"
- Q2: "Who are the primary users? What is their technical level?"
- Q3: "What is the expected scale? (users per day, data volume, request rate)"

## Phase 2 — Technical Constraints (only after Phase 1 is fully answered)

- Q4: "What deployment environment will you use?"
- Q5: "Do you have any technology stack requirements or preferences?"
- Q6: "What are the non-negotiable requirements? (latency, uptime, compliance, budget)"

## Phase 3 — Synthesis (only after all questions are answered)

1. Load 'assets/plan-template.md' for the output format
2. Fill in every section of the template using the gathered requirements
3. Present the completed plan to the user
4. Ask: "Does this plan accurately capture your requirements? What would you change?"
5. Iterate on feedback until the user confirms
```

---

## 模式 5：Pipeline

复杂任务最怕什么？跳步骤、忽略指令。

Pipeline 用硬检查点解决这个问题。

![Pipeline 模式](https://pbs.twimg.com/media/HDoE195bEAABitY?format=jpg&name=small)

指令本身就是工作流定义。实现明确的门控条件（比如"docstring 生成后要用户批准才能进入组装阶段"），agent 就没法绕过复杂任务直接给你一个未验证的结果。

这个模式把所有可选目录都用上：不同步骤加载不同的参考文件和模板，上下文窗口保持干净。

看这个文档流水线——门控条件很明确：用户确认 docstring 之前，不能进入组装阶段：

```yaml
# skills/doc-pipeline/SKILL.md
---
name: doc-pipeline
description: Generates API documentation from Python source code through a multi-step pipeline. Use when the user asks to document a module, generate API docs, or create documentation from code.
metadata:
  pattern: pipeline
  steps: "4"
---

You are running a documentation generation pipeline. Execute each step in order. Do NOT skip steps or proceed if a step fails.

## Step 1 — Parse & Inventory
Analyze the user's Python code to extract all public classes, functions, and constants. Present the inventory as a checklist. Ask: "Is this the complete public API you want documented?"

## Step 2 — Generate Docstrings
For each function lacking a docstring:
- Load 'references/docstring-style.md' for the required format
- Generate a docstring following the style guide exactly
- Present each generated docstring for user approval
Do NOT proceed to Step 3 until the user confirms.

## Step 3 — Assemble Documentation
Load 'assets/api-doc-template.md' for the output structure. Compile all classes, functions, and docstrings into a single API reference document.

## Step 4 — Quality Check
Review against 'references/quality-checklist.md':
- Every public symbol documented
- Every parameter has a type and description
- At least one usage example per function
Report results. Fix issues before presenting the final document.
```

---

## 怎么选？

每种模式解决的问题不一样：

![决策树：如何选择合适的模式](https://pbs.twimg.com/media/HDoFWovXAAsbb8C?format=jpg&name=small)

| 你的需求 | 用这个 |
|---------|-------|
| 给 agent 注入特定库/框架的知识 | Tool Wrapper |
| 按固定模板生成文档/代码 | Generator |
| 按标准审查代码/内容 | Reviewer |
| 先收集需求再产出 | Inversion |
| 多步骤、带检查点的复杂流程 | Pipeline |

---

## 模式可以组合

这些模式不是互斥的。

Pipeline 可以在最后加个 Reviewer 步骤，双重检查自己的工作。Generator 可以一开始用 Inversion 收集变量，再填充模板。

ADK 的 `SkillToolset` 加上渐进式披露，agent 只在运行时为它真正需要的模式花费上下文 token。

别再把一堆复杂指令塞进一个系统提示词了。拆开，选对模式，构建可靠的 agent。

---

以上就是 Google Cloud Tech 团队总结的 5 种 Agent Skill 设计模式。核心思路是：**不要让一个 skill 承担所有职责，而是拆分成单一职责的模式，按需组合**。这样既清晰，又省 token。

原文链接：https://x.com/GoogleCloudTech/status/1897364820231684508

原作者：GoogleCloudTech
