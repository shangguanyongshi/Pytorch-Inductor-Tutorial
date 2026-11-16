# AI 编译器系列：从计算图到执行代码

[← AI Infra 一本通](../README.md) · [模型系列](../models/README.md) · [推理与 vLLM 系列](../inference/README.md)

模型表达了要做什么计算，编译器决定这些计算如何被转换、优化与执行。本系列以 PyTorch 编译栈为主线，连接算子语义、图优化、代码生成与推理系统中的编译集成。

## 五个阅读入口

| 教程 | 学习重点 | 阅读入口 |
| :--- | :--- | :--- |
| Inductor | Dynamo / FX 到降低、调度、融合与代码生成；提供管线、编译器设计和核心类三个视角 | [开始阅读](Inductor%20Introduction/README.md) |
| vLLM 中的 Inductor | `torch.compile` 在推理服务中的集成、图切分、CUDA Graph、缓存与运行时 | [开始阅读](inductor%20in%20vllm%20book/README.md) |
| 基础算子 · ATen Ops | 算子的数学语义、张量操作与 Inductor 降级路径 | [开始阅读](operator/README.md) |
| Triton | 高层全景与编译器设计，从 DSL、TTIR / TTGIR 到 GPU 后端 | [开始阅读](Triton%20Introduction/README.md) |
| MLIR | 先建立 IR / Dialect 全景，再深入对象、def-use 与重写机制 | [开始阅读](MLIR/README.md) |

## 按目标选择路线

- **理解 PyTorch 编译管线**：[Inductor 管线全景](Inductor%20Introduction/skeleton_tutorial/README.md) → [编译器设计视角](Inductor%20Introduction/compiler_view_tutorial/README.md) → [核心类分析](Inductor%20Introduction/key_classes_analysis/README.md)。
- **理解编译与推理的结合**：Inductor → [vLLM 中的 Inductor](inductor%20in%20vllm%20book/README.md)；需要更完整的引擎架构背景时，补读 [Book7](../inference/book7-vllm-v1-architecture/README.md)。
- **深入算子与 GPU 编译**：[基础算子](operator/README.md) → [Triton 高层导论](Triton%20Introduction/High%20level%20Introduction%20of%20triton/README.md) → [MLIR 全景](MLIR/MLIR%20high%20level%20overview/README.md) → [Triton 编译器设计](Triton%20Introduction/triton_compiler_view_tutorial/README.md)。
- **研究编译基础设施**：MLIR 全景 → [以编译器视角理解 MLIR](MLIR/compiler-view-of-MLIR/README.md)，沿 IR 的表示、构建、重写与销毁深入。

建议熟悉 Python、PyTorch 与基本张量操作。更具体的编译原理、GPU 编程和硬件要求见各教程首页。完整细分路线、章节索引及教材映射见[编译器学习指南](../docs/compiler-reading-guide.md)。

## 配套代码与版本

[数据流全景示例](code/src/data_flow_panorama.py)用于观察 Inductor 管线；[算子核验脚本](operator/_examples/)随算子教程组织。实验运行依赖对应的 PyTorch、设备与编译环境。

《vLLM 中的 Inductor》以 vLLM v0.27.1 为事实基准，Book7、Book8 采用 v0.30.0 阅读锚。不同材料的源码版本、实验环境与结论口径分别保留，不将它们视为同一次测量。

部分历史教材引用了未随书收录的源码工作区和实验产物，使用前请查看[源码与实验资源说明](../docs/compiler-source-resources.md)。
