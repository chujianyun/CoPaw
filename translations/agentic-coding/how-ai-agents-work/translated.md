原文链接：[How AI Agents Work](https://x.com/morganlinton/status/2033564052312801694)
候选标题：
1. AI Agent 到底是怎么工作的？一篇文章讲清楚
2. 非程序员也能看懂的 AI Agent 工作原理
3. 从工具定义到执行循环：AI Agent 完整工作流程拆解

原标题：How AI Agents Work
原作者：Morgan Linton
译者：悟鸣

---

最近每周都要给越来越多的人解释 AI Agent 是怎么回事。有时候是技术人员想深入了解，但更多时候是亲朋好友，他们不懂技术，却想知道 AI Agent 背后到底是怎么运作的。

这篇文章是写给那些"中间派"的——你不是天天写代码的软件工程师，但也算不上完全不懂技术。

先说一句，如果你是软件工程师，真的想深入研究 Agent 的工作原理，我建议你别往下看了，直接去看我开源的小型 AI Agent 项目，GitHub 地址在这：

我个人觉得，如果你会写代码，了解 Agent 最好的方式就是看一个简单 Agent 的代码。但就像我说的，这篇文章不是写给你的。如果你还在读，说明你想更深入了解 AI Agent 的底层逻辑，但又不是那种能直接跳进 GitHub 仓库看代码的人。

既然最近解释了这么多次，我干脆写篇文章，让所有人，不管懂不懂技术，都能轻松理解 AI Agent 的工作原理。以后再有人问我，我直接甩这篇文章，省得咱们都费时间。

好了，废话不多说。如果你还在，那我们开始吧。我会把 AI Agent 的每个核心组件都讲一遍，从头说起。

## 第一部分：工具定义（Tool Definitions）

AI Agent 在做任何事之前，得先知道自己有哪些工具可用。这就是工具定义的作用——让 Agent 在开始回答问题或执行任务之前，先搞清楚自己有什么"超能力"。

有一点要注意，这跟模型训练时已经学到的知识是两回事。举个例子，一个基础的大语言模型可能知道一些常识，但如果你问它"加州伯克利现在的天气怎么样"，它完全不知道。

模型不知道答案的时候会干嘛？瞎猜。我们都见过模型瞎猜的结果——产生幻觉，答案往往莫名其妙。工具的作用就是让模型在面对那些本来只能猜的问题时，有办法准确回答。

工具定义通常包含三个核心部分：

1. **名称（Name）**——工具叫什么？
2. **描述（Description）**——工具做什么、什么时候用
3. **参数模式（Parameter schema）**——需要传什么参数

这是一个查询天气工具的简单定义示例：

```json
{
  "name": "get_weather",
  "description": "Returns the current weather for a given city. Use this when the user asks about weather conditions.",
  "input_schema": {
    "type": "object",
    "properties": {
      "city": {
        "type": "string",
        "description": "The name of the city, e.g. 'Berkeley'"
      },
      "units": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "Temperature units to return"
      }
    },
    "required": ["city"]
  }
}
```

关于工具定义，关键要理解一点：每次请求时，工具定义会连同对话一起传给模型。

但这里有个重要的区别——模型不需要访问工具的代码，只需要知道它的模式（schema）。它只需要知道这个工具存在，以及什么时候该用它。

## 第二部分：Agent 循环（The Agent Loop）

好，现在模型知道工具存在了，接下来该用它了。我准备去买个 Gordo 卷饼，然后去 Tilden 公园徒步，现在确实需要知道伯克利的天气。

### 第一步：发起请求

你的应用向大语言模型发送请求。这个请求包含：

1. 系统提示词（告诉模型该怎么做）
2. 对话历史（之前的消息）
3. 工具定义（第一部分提到的那些模式）
4. 用户最新的消息

### 第二步：模型决策

关键时刻到了，模型要决定：它能不用工具就准确回答吗？还是需要借助工具？

如果决定用工具，它不会真的去调用什么。相反，它返回一个结构化的工具调用对象，本质上就是模型在说"我想用这些参数运行这个工具"——比如这样：

```json
{
  "type": "tool_use",
  "name": "get_weather",
  "input": {
    "city": "Berkeley",
    "units": "fahrenheit"
  }
}
```

我发现很多人在这点上都搞混了，我理解，确实有点绕。这时候模型并没有真正运行代码或发网络请求。它只是生成了一段文本（通常是 JSON 格式），描述它想做什么。

接下来有意思的部分来了。单次工具调用确实不错，但真正让一个东西成为 Agent 的，是能够把多个步骤串联起来的能力——规划、执行、观察结果，然后决定下一步做什么。

这就是 Agent 循环（有时也叫编排循环）负责的事情。

```typescript
while not done:
    response = call_llm(conversation_history, tools)

    if response is final answer:
        return response

    if response contains tool_calls:
        for each tool_call:
            result = execute(tool_call)
            append result to conversation_history

        continue loop
```

这个循环会一直运行：调用模型、执行工具、把结果反馈回去，直到模型返回一个没有工具调用的响应，表示任务完成。

这个设计的强大之处在于，模型可以在任务中途调整策略。如果它调用了搜索工具但结果不理想，它可能会换一个工具、优化查询，或者向用户请求更明确的指示。对话历史会累积所有这些上下文，模型每次都会基于完整信息进行推理。

## 第三部分：记忆（Memory）

来说说记忆，因为每个人都遇到过那种尴尬时刻——你信任的 Agent 突然像失忆了一样。

每次调用大语言模型都是无状态的，也就是说，模型本身在调用之间是没有记忆的。是运行时负责维护对话线程，每次请求时把完整历史传进去。随着 Agent 任务越来越长，这个历史记录会变得很大，生产环境的运行时通常需要处理上下文窗口限制、总结旧步骤，或者使用外部存储。

这也是为什么前沿模型公司一直在增加上下文窗口大小——这让运行时的工作更轻松，也帮你那个 AI Agent 小伙伴记住更多东西。

## 第四部分：工具执行（Tool Execution）

现在到了我个人最喜欢的部分——真正干活的地方。当工具实际运行时，它通常会做以下几件事之一：调用外部 API、读写数据库、执行代码，或者操作文件系统。

举个（相对）简单的例子——一个典型的 API 调用在 HTTP 层面是什么样的。

```python
def get_weather(city: str, units: str = "celsius") -> dict:
    response = requests.get(
        "https://api.weather.com/v1/current",
        params={"q": city, "units": units},
        headers={"Authorization": f"Bearer {API_KEY}"}
    )
    response.raise_for_status()
    return response.json()
```

看不懂这段代码没关系。这就是普通的应用代码，在这个例子里是一个简单的 Python 函数，调用天气 API 获取天气数据。

这里的关键概念是：在执行层，你的工具才真正执行它被设计来完成的功能。

工具运行完成后，结果会反馈给模型，模型会对结果进行推理，然后决定是继续调用更多工具，还是已经可以把结果返回给用户了。

编排循环会重复这个周期，直到任务完成。

## 总结

就这些，完事了。如果你读到这里，现在你已经知道 AI Agent 是怎么工作的了。感谢阅读！

---

**文章摘要**：
本文用通俗易懂的方式讲解了 AI Agent 的四个核心组件：工具定义、Agent 循环、记忆机制和工具执行。从模型如何知道有哪些工具可用，到如何通过循环实现多步骤任务，再到记忆管理的挑战和工具的实际执行，完整梳理了 AI Agent 的工作原理。适合非程序员背景但想深入了解 AI Agent 的读者。
