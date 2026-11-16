# 推理与 vLLM 系列：从系统原理到运行现场

[← AI Infra 一本通](../README.md) · [模型系列](../models/README.md) · [AI 编译器系列](../compilers/README.md)

模型的一次前向只是起点。服务系统还需要组织请求、管理缓存、安排执行，并在延迟、吞吐与资源约束之间作出选择。这三册依次回答：推理为什么有这些约束，vLLM 如何组织系统，源码如何把设计变成运行行为。

## 三册怎样衔接？

| 书籍 | 这一册解决什么问题 | 阅读入口 |
| :--- | :--- | :--- |
| Book6 · LLM 推理系统原理：计算、存储、调度与生成 | 建立引擎无关的推理理论与算法基础 | [开始阅读](book6-inference-systems-intro/README.md) |
| Book7 · vLLM V1 架构剖析：全景、协作与设计原则 | 建立系统全景，理解职责分工与设计取舍 | [开始阅读](book7-vllm-v1-architecture/README.md) |
| Book8 · vLLM V1 源码剖析：从对象协作到运行现场 | 沿对象、状态、调用路径和观测材料走读实现 | [开始阅读](book8-vllm-v1-source-code/README.md) |

## 推荐阅读顺序

**Book6 → Book7 → Book8**。

- 初学推理系统：从 Book6 的计算与存储基础出发，再进入具体引擎。
- 想快速建立 vLLM 地图：从 Book7 开始，遇到 KV cache、调度与并行原理时回查 Book6。
- 已了解架构、准备读源码：从 Book8 的总目录选择请求、执行、并行、扩展或诊断相关章节。

阅读需要模型架构基础，可由[模型系列](../models/README.md)补齐。完整 mini 引擎、模型注册及设备实验按书中的实践说明选择，不是通读理论与架构的强制前置。

## 版本与配套材料

Book7、Book8 的阅读锚为 vLLM v0.30.0；Ascend 补充实现、硬件观测与实验环境请分别查看书内版本附录。Book6 的理论、教学构造与硬件实验也按其章节说明区分。

各书 README 提供章节、代码和 HTML 阅读版入口。HTML 文件可下载后在浏览器打开；GitHub 文件页不等同于独立阅读网站。

## 继续深入编译执行

[《vLLM 中的 Inductor》](../compilers/inductor%20in%20vllm%20book/README.md)从编译器视角解释 `torch.compile` 的工业集成，归入 AI 编译器系列。建议先阅读 [Inductor 教程](../compilers/Inductor%20Introduction/README.md)，再研究编译与运行时的结合。

该编译专题以 vLLM v0.27.1 为事实基准，与 Book7、Book8 的版本不同；跨书比较时应保留这一差异。
