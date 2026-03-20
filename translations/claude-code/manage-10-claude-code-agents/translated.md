原文链接：https://x.com/ArtemXTech/status/2033588201844040141
候选标题：
1. 我怎么同时管理 10 个 Claude Code Agent，还没把自己搞疯（94分）
2. 从一堆标签页到可控工作区：他的多 Agent 管理方法很实用（92分）
3. 多 Agent 不乱套的关键，不是多开窗口，而是加一个调度层（91分）
原标题：How I Manage 10 Claude Code Agents Without Losing My Mind
原作者：Artem Zhutov
译者：悟鸣
---

# 我是怎么同时管理 10 个 Claude Code Agent，还没把自己搞疯的

我每天都会同时跑多个 Claude Code Agent。

它们一边做研究、一边写草稿、一边准备视频脚本，很多事情并行推进，但我不会把这些任务搞混。

不过一开始并不是这样。

最早的时候，我打开 Claude Code 开始干活。接着又冒出第二个任务，于是我再开一个标签页。然后第三个、第四个……很快我就有了 10 个标签页。

问题也马上来了。

我根本不知道每个标签页里到底在发生什么。来回切换只会把节奏打碎。会话会慢慢变“死”，上下文也会逐渐丢掉。

这个坑，我踩得很完整。

## cmux：不是标签页，而是隔离工作区

真正改变这一切的工具，是 **cmux**，一个终端工作区管理器。

它不是帮你多开一个 tab，而是给你一个**隔离的 workspace（工作区）**。

每个工作区里都有自己的终端，也可以继续在里面再开其他终端；同时它还支持热键切换。

但真正厉害的地方不在这里。

**cmux 是可编程的。**Claude Code 可以通过程序化方式访问任意工作区里的内容。

比如：

```bash
cmux list-workspaces
```

调度 Agent 看到的是所有工作区的名字，而不是“第 4 个标签页”这种一团糟的东西。

它还可以直接读取任意工作区当前屏幕上的内容：

```bash
cmux read-screen --workspace workspace:1
```

这一步不会打断那个 Agent，只是看看它现在在干嘛。

而且它还能直接向某个工作区发消息：

```bash
cmux send --workspace workspace:1 "what was our progress today"
```

那个工作区里的 Agent 就会开始处理这个任务。

调度 Agent 可以先睡 15 秒，等回复回来，再去读屏幕，于是你就能看到那个 Agent 的输出。

Claude 就这样实现了不同工作区之间的 Agent 通信。

## 调度者：一个 Agent 管其他 Agent

这里的核心设计是：让一个 Claude Code Agent 扮演**调度者（orchestrator）**，负责拉起和控制其他 Agent。

作者会保留一个主调度工作区，然后再配一个 cmux skill，专门告诉 Agent 怎么通过程序调用 cmux。

比如，他只想拉起一个工作区来回顾当天进展，那系统就会创建一个叫 **daily review** 的工作区，并把 prompt 设成：

“读取今天的 daily note，然后总结里面写了什么。”

接着，一个 Claude Code Agent 就会在那个工作区里开始干活。

这个模式很清楚：

你可以为每一个任务，分配一个独立的隔离工作区。

而你自己，不需要同时跟 10 个 Agent 分别对话。

你只需要跟**一个主 Agent**说话，剩下的由它去管。

> 我只跟一个 Agent 对话，而这个 Agent 负责管理其他 Agent。

## 仪表盘：不发疯的关键

但新的问题又来了：

就算你把任务拆进不同工作区了，**你怎么追踪这些 session 的状态？**

作者的做法是：**用 Obsidian + Obsidian Bases 做一个仪表盘。**

每个工作区都会在 Obsidian 里对应一个 session 文件。仪表盘会自动生成。

每个 session 都有一个关联字段，指向它所属的 dashboard。Obsidian Base 会自动查询所有关联 session，展示它们的：

- 状态
- 日期
- 标题
- 关联工作区

这样一来，你创建一个 session，把它连到 dashboard，它就会自动出现，不需要手工维护。

当你拉起一个新工作区时，Agent 会自己创建对应的 session 文件，并把它挂到 dashboard 上，剩下的交给 Base 自动处理。

## 没验证过，就不算完成

作者有个很关键的原则：

**任何事情，在你亲自验证之前，都不能算 done。**

你要去看 dashboard，检查输出结果，然后写评论。

主调度 Agent 会读到这些评论，再把反馈转发给对应的 Agent。

一个 session 里应该有这些东西：

- 目标是什么
- 当前进度如何
- 最终产出是什么
- done 的定义是什么

这就不只是“跑了很多 Agent”，而是形成了一个能收口、能验收、能继续迭代的流程。

## 整个闭环是怎么跑起来的

作者把完整流程梳理得很清楚：

你先有一份 **daily note**，用来规划今天要做什么。

调度 Agent 先读取这份计划，理解你今天的意图。然后基于这些意图去创建不同 session，再拉起对应的工作区，让各个 Agent 开始执行。

你可以随时查看进度，也可以直接给某个任务写评论。

当 Agent 再次读取文件时，就能看到你的评论并继续往下做。

整个闭环就是：

**daily note → sessions → spawn workspaces → verify output → comment → orchestrator relays**

也就是：

**日计划 → 任务会话 → 创建工作区 → 检查结果 → 写反馈 → 调度者继续转发执行**

这套流程的重点不是“并行跑更多 Agent”，而是让整个过程**可见、可控、可反馈**。

## 从标签页思维，切换到工作区思维

作者最后的感受很真实。

以前他面对的是一种“幽灵终端 + 光标乱飞”的混乱状态。标签页这种抽象并没有真正帮到他，反而让他从去年夏天开始一直处在一种被压着打的感觉里。

而现在，cmux 这套工作区机制明显更好用。

它给了每个任务一个独立空间。作者又在上面补了 session 和 dashboard 这两层，于是整套系统变得更可扩展、更可控，也和 Obsidian 打通了。

## 相关资源

获取 cmux skill 和 orchestrator 配置：
https://cmux-artemzhutov.netlify.app/

完整演示视频：
https://youtu.be/_gBw4j-UKBg

---

摘要：
这篇文章讲的是作者如何把“多开标签页跑 Agent”的混乱状态，升级成“调度者 + 隔离工作区 + 仪表盘”的多 Agent 工作流。核心不是并行本身，而是可追踪、可验证、可反馈。对做 Agent 编排、任务管理和个人知识工作流的人来说，这套方法很有参考价值。