# 模型系列：从 Transformer 原典到前沿混合架构

[← AI Infra 一本通](../README.md) · [推理与 vLLM 系列](../inference/README.md) · [AI 编译器系列](../compilers/README.md)

模型的演进不是组件名称的堆叠。这五册沿着一条主线展开：先理解 Transformer 的完整计算，再逐步改变训练目标、组件插槽、规模策略与注意力机制，理解每项设计解决的问题和付出的代价。

## 从哪一本开始？

| 书籍 | 主要内容 | 阅读入口 |
| :--- | :--- | :--- |
| Book1 · Transformer 原典：从序列建模到完整计算 | 原始架构、数学推导与可复现实验 | [开始阅读](book1-transformer-original/README.md) |
| Book2 · 预训练革命：目标、架构、配方与规模 | 预训练范式、模型演进与训练实践 | [开始阅读](book2-pretraining-revolution/README.md) |
| Book3 · 现代开源骨架：LLaMA 与组件化时代 | 从 GPT-2 到现代稠密模型的组件改造 | [开始阅读](book3-modern-open-source-skeleton/README.md) |
| Book4 · 规模与效率：MoE、MLA 与旗舰世代 | 参数、计算、状态与数值表示的取舍 | [开始阅读](book4-scale-and-efficiency/README.md) |
| Book5 · 前沿混合架构：稀疏读取、固定状态与长上下文 | 窗口、稀疏、递推及整机组合 | [开始阅读](book5-frontier-hybrid-architectures/README.md) |

## 推荐阅读顺序

**Book1 → Book2 → Book3 → Book4 → Book5**。

- 初次系统学习：从 Book1 开始，把完整计算与基础概念建立起来。
- 已熟悉 Transformer：可从 Book2 的预训练范式或 Book3 的组件化骨架切入，按需返回前册。
- 关注 MoE、MLA 或混合架构：先掌握 Book3 的稠密骨架，再进入 Book4、Book5。

建议具备 Python、PyTorch、线性代数与反向传播基础。理论阅读与完整训练项目可以分开进行，实践依赖、数据和设备要求以各书为准。

## 模型之后，继续读什么？

- 想知道模型如何被高效运行：进入 [Book6 · LLM 推理系统原理](../inference/book6-inference-systems-intro/README.md)。
- 想理解算子如何实现和编译：进入 [基础算子教程](../compilers/operator/README.md)与 [Inductor 教程](../compilers/Inductor%20Introduction/README.md)。
- 想按技术演进查阅：查看[跨系列阅读路线与技术编年史](../docs/from-models-to-vllm.md)。
