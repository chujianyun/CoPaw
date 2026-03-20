# LLM 的幻觉不是数据问题

> 原文：Hallucinations in LLMs Are Not a Bug in the Data
> 来源：Towards Data Science
> 发布时间：2026-03-16
> 原文链接：https://towardsdatascience.com/hallucinations-in-llms-are-not-a-bug-in-the-data/

---

## 核心观点

**LLM 的幻觉不是数据质量问题，不是训练问题，也不是可以通过 RLHF、更好的过滤或更大的上下文窗口解决的问题。它是这些系统被优化去做的事情的结构性属性。**

---

## 主要内容

### 残差流的秘密

实验设置很简单：

1. 取一个事实性提示（transformer 应该检索存储关联的那种）
2. 两种条件运行：模型产生正确答案 / 模型产生自信的错误答案（幻觉）
3. 追踪残差流（internal representation vector）逐层通过网络的轨迹

**关键问题**：两条轨迹的分歧，是因为模型简单地缺乏相关关联（路径更短）？还是因为它们走的方向不同（相同距离，不同方向）？

**答案**：第二种。路径长度相同，指向不同位置。

### 图 1 的启示

当 LLM 产生幻觉时，内部表示不是变空白，而是**旋转**。正确和错误两条路径经过相同的距离，但在表示空间中走向不同的地方。

**几何学告诉你输出 logits 无法告诉你的东西**：模型知道正确答案在哪里，但它去了别处。

---

## 承诺比率（Commitment Ratio）

论文引入了一个指标：**承诺比率 κ**——在每一层，模型有多少概率质量被主动导向或背离正确答案。

### 正确处理

κ 在网络中单调上升（红色、蓝色和深灰色曲线）。模型对正确答案的承诺是逐步建立的。这是检索学习关联的系统应有的表现。

### 幻觉处理

κ 不是简单地保持平坦（这表示检索失败），而是**崩溃**了。在所有测试的模型中，κ 在最终层恢复之前达到显著低于起始值的最小值。

在 LLaMA-2 13B 和 Mistral 7B 中，κ 最低降到 **κ_min = 0.08**。p 值低于 10⁻¹⁰⁰。这不是"微妙"的效果。

### 关键发现

> 模型不是在失败寻找正确答案。它是在主动地将概率质量从正确答案移开——就在正确条件下它应该将概率移向正确答案的相同层。

这不是检索失败。**这是一个决策。**

---

## 三个 regime（ regime = 状态/模式）

七个模型没有沿任何幻觉行为轴连续分布。它们落入**三个 distinct clusters（不同簇）**：

| 参数规模 | 表现 |
|----------|------|
| **1B** | 注意力重新分配开始——一些几何分离——但抑制不完整 |
| **1.6B–3B** | 中间级抑制。κ 崩溃存在但较浅。StableLM-2 1.6B 达到 κ_min = 0.32 |
| **Gemma 2 2B** | 与 LLaMA-2 13B 和 Mistral 7B 的抑制深度相同（κ_min = 0.08） |

**重要发现**：Gemma 2 2B 的参数只是后者的零头，但达到了相同的抑制深度。

> 某种真实的 architecture 层面的东西正在发生，不仅仅是规模的函数。Architecture 选择——注意力机制、归一化、层设计——独立于参数数量决定抑制深度的上限。这是一个**相结构（phase structure）**。

---

## 幻觉检测

你可以用这个几何特征来构建幻觉检测器——在幻觉到达输出之前识别抑制事件的探针。它们效果很好。但它们是**局部的**。

在事实检索上训练的探针不能干净地迁移到推理任务或不同知识领域。几何特征变化足够大，检测会降级。

> 这不是方法的缺陷。这是信息。它告诉你监控需要是**领域特定的**，针对每个部署上下文校准，不是安装一次就忘了。

**运营结论**：每个领域一个监控器，用该领域的代表性数据训练。

---

## 几何学无法修复什么

这篇论文记录的 override 机制不是"等待修补的 bug"。它是用于训练 LLM 的**目标函数的直接后果**。

Next-token prediction over discrete sequences 不给模型任何机制来优先考虑事实准确性而不是上下文一致性。训练信号无法区分它们。

> 模型没有在撒谎。它在做它被优化去做的事情。**这就是让人不舒服的部分。**

### 根本问题

上下文预测和事实 groundedness 之间的紧张关系不会消失，直到模型的**世界表示不是来自 token 共现**。这需要不同的 architecture。

---

## 为什么这项工作仍然重要

准确描述当前 LLM 失败模式的 infrastructure，是过渡到更好模型的必要步骤。我们不能在没有详细了解前身实际上在做什么的情况下设计后继 architecture。

这项工作告诉我们一些具体的东西：

- 在自回归 LLM（transformer architecture）中，正确和错误事实处理的几何学是**旋转性**分歧，而不是**量级性**分歧
- 分歧是**主动的**而不是被动的
- 抑制深度是 **architecture 门控的**，不仅仅是规模的函数
- 几何特征跨领域迁移，但有系统性但有限的降级

---

## 推荐阅读

- Chris Olah 等人。2020. Zoom in: An introduction to circuits. Distill
- Nelson Elhage 等人。2021. A mathematical framework for transformer circuits. Transformer Circuits Thread
- Tom B. Brown 等人。2020. Language models are few-shot learners. NeurIPS 2020
- Bereska, L., & Gavves, E. (2024). Mechanistic interpretability for AI safety — a review. arXiv:2404.14082
- Guillaume Alain and Yoshua Bengio. 2016. Understanding intermediate layers using linear classifier probes. ICLR

---

*整理时间：2026-03-19*
