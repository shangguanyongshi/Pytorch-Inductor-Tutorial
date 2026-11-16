# AI Infra Handbook · AI Infra 一本通

**从模型原理，到推理系统，再到 AI 编译器。**

模型为什么这样设计？推理引擎如何把它高效运行起来？编译器又如何把计算图变成执行代码？

这套中文系列教程，沿着**模型结构 → 推理机制 → 系统架构 → 编译执行**，把论文里的思想、源码里的实现与实践中的现象连接起来。你可以沿主线系统学习，也可以从正在解决的问题出发，直接进入某一本书。

**[模型系列](models/README.md) · [推理与 vLLM 系列](inference/README.md) · [AI 编译器系列](compilers/README.md)**

## 你想从哪里开始？

| 你的学习目标 | 从这里开始 |
| :--- | :--- |
| 理解 Transformer 与现代模型 | [Book1 · Transformer 原典](models/book1-transformer-original/README.md) |
| 理解推理速度与显存开销 | [Book6 · 推理系统原理](inference/book6-inference-systems-intro/README.md) |
| 看懂 vLLM 的系统架构 | [Book7 · vLLM V1 架构](inference/book7-vllm-v1-architecture/README.md) |
| 深入 `torch.compile` 与编译优化 | [Inductor 教程](compilers/Inductor%20Introduction/README.md) |

**阅读基础**：熟悉 Python、PyTorch 与基本线性代数会更顺畅。模型系列按册递进；推理系列以模型基础为起点；编译器系列的具体先修要求见各教程首页。

## 模型系列：理解模型是怎样一步步造出来的

从 Transformer 原典出发，沿着训练目标、组件插槽、规模效率与长上下文，理解每一次架构变化要解决的问题。

| 书籍 | 核心问题 | 开始阅读 |
| :--- | :--- | :--- |
| **Book1 · Transformer 原典** | 注意力、位置、残差与训练过程怎样组成完整模型？ | [进入本书](models/book1-transformer-original/README.md) |
| **Book2 · 预训练革命** | BERT、GPT、T5 为什么走向不同的目标与架构？ | [进入本书](models/book2-pretraining-revolution/README.md) |
| **Book3 · 现代开源骨架** | 从 GPT-2 到 LLaMA，模型的各个组件怎样演进？ | [进入本书](models/book3-modern-open-source-skeleton/README.md) |
| **Book4 · 规模与效率** | MoE、MLA 等设计如何取舍参数、计算、状态与数值表示？ | [进入本书](models/book4-scale-and-efficiency/README.md) |
| **Book5 · 前沿混合架构** | 稀疏读取、固定状态与混合架构怎样应对长上下文？ | [进入本书](models/book5-frontier-hybrid-architectures/README.md) |

[查看模型系列的完整学习路线 →](models/README.md)

## 推理与 vLLM 系列：让模型成为可以服务的系统

先理解推理的计算、存储与调度规律，再看 vLLM 如何组织请求、状态和执行，最后沿源码走到运行现场。

| 书籍 | 核心问题 | 开始阅读 |
| :--- | :--- | :--- |
| **Book6 · LLM 推理系统原理** | 计算、存储、调度与生成算法，怎样共同决定推理效率？ | [进入本书](inference/book6-inference-systems-intro/README.md) |
| **Book7 · vLLM V1 架构剖析** | 引擎的各部分如何分工、协作，又为什么这样设计？ | [进入本书](inference/book7-vllm-v1-architecture/README.md) |
| **Book8 · vLLM V1 源码剖析** | 请求怎样穿过对象、状态与调用链，最终变成真实执行？ | [进入本书](inference/book8-vllm-v1-source-code/README.md) |

[查看推理与 vLLM 系列的完整学习路线 →](inference/README.md)

## AI 编译器系列：从算子与计算图，到执行代码

以 Inductor 为入口，向下理解算子语义、Triton 与 MLIR，向上理解编译技术如何进入真实推理系统。

| 教程 | 核心问题 | 开始阅读 |
| :--- | :--- | :--- |
| **Inductor** | PyTorch 编译管线如何完成图优化、降低、调度、融合与代码生成？ | [进入教程](compilers/Inductor%20Introduction/README.md) |
| **vLLM 中的 Inductor** | `torch.compile` 如何与推理运行时、CUDA Graph 和缓存机制协作？ | [进入本书](compilers/inductor%20in%20vllm%20book/README.md) |
| **基础算子 · ATen Ops** | 算子在计算什么、如何操作张量，又如何被编译器降低？ | [进入教程](compilers/operator/README.md) |
| **Triton** | 从 DSL 到 GPU 机器码，编译器的各层分别解决什么问题？ | [进入教程](compilers/Triton%20Introduction/README.md) |
| **MLIR** | IR、Dialect、def-use 与重写机制如何支撑编译器构建？ | [进入教程](compilers/MLIR/README.md) |

[查看 AI 编译器系列的完整学习路线 →](compilers/README.md)

## 这套书怎么读？

- **先理解问题，再理解方案。** 关注一种架构或优化为什么出现、解决了什么问题，以及它带来的新约束。
- **把原理和实现对起来。** 模型册结合论文与数学推导，系统与编译器册结合架构、源码和执行流程；具体依据以各章引用为准。
- **按需实践。** 随书包含数学核验、教学代码、图表与部分实验材料。完整训练、mini 引擎和硬件实验有各自的环境要求，不是阅读所有理论章节的统一门槛。
- **留意版本与证据。** 不同书籍使用的 PyTorch、vLLM、编译器版本和硬件条件并不相同。测量结果、教学构造与架构分析分别按各书说明理解。

想串起整条主线，可以继续查看[从模型到 vLLM 的阅读路线与技术编年史](docs/from-models-to-vllm.md)。编译器方向的细分路线见[编译器学习指南](docs/compiler-reading-guide.md)。

## 阅读、反馈与共建

直接点击上面的书籍入口，再从各书目录进入章节即可。正文、插图和随书代码都在这一个仓库中；部分书籍还提供可下载后在浏览器打开的 HTML 阅读版。

发现错字、推导问题、失效链接，或有更清晰的解释，欢迎通过仓库顶部的 **Issues** 或 **Pull requests** 反馈。请尽量附上书名、章节和具体位置；源码与实验问题也请注明版本和环境。

如果这套书对你有帮助，欢迎 **Star 收藏**，也欢迎把这个总入口分享给正在学习模型、推理系统或 AI 编译器的朋友。

**作者：[Allen-C-Guan](https://github.com/Allen-C-Guan)**
