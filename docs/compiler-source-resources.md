# 编译器源码与实验资源说明

[← AI Infra 一本通](../README.md) · [AI 编译器系列](../compilers/README.md)

本仓库收录书稿、插图及随书代码，不包含全部上游编译器源码、原写作工作区与实验生成物。部分历史正文中的相对链接指向这些外部材料，保留其原始定位；它们不是当前仓库中可以直接打开的文件。

## LLVM 与 MLIR

MLIR 机制教程标注的源码版本为 **LLVM 19.1.7**。可以从[官方固定版本源码树](https://github.com/llvm/llvm-project/tree/llvmorg-19.1.7/mlir)查阅；例如 [`Operation.h`](https://github.com/llvm/llvm-project/blob/llvmorg-19.1.7/mlir/include/mlir/IR/Operation.h)。

原稿中的 `MLIR-Tutorial/third_party/llvm-project/mlir/` 对应原工作区的 LLVM 源码路径。`MLIR-Tutorial/4-define_attribute/`、`5-define_operation/`、`9-rewrite_pattern/` 等是另外的教学工程；其中构建产生的 `*.inc` 等文件也没有随书收录。官方 LLVM 源码不包含这些 NorthStar 教学工程或其生成物。

## PyTorch 源码与编译日志

原稿中的 `torch/_inductor/...` 表示对应 PyTorch 源码快照内的路径。版本和行号按原章节说明理解；不能直接用最新分支的相同行号替代旧稿依据。

`artifacts/`、`torch_compile_debug/`、`repro.py` 以及部分补充笔记属于原工作区资源，并未全部提交到本仓库。正文保留这些引用，不代表对应文件可以从本仓下载。

现有可浏览的配套入口包括：

- [Inductor 数据流全景示例](../compilers/code/src/data_flow_panorama.py)。
- [算子教程与核验脚本入口](../compilers/operator/README.md)。
- [编译器学习指南](compiler-reading-guide.md)中的运行环境说明。

## 阅读与复现的区别

正文可以直接阅读；完整复现实验还需要对应版本的依赖、硬件、模型和原始资源。已有截图、图表或归档读数不等于当前环境重新测得的结果。

推理系列的工具快照也有各自的使用边界，分别见 [Book7 代码说明](../inference/book7-vllm-v1-architecture/code/README.md)和 [Book8 代码说明](../inference/book8-vllm-v1-source-code/code/README.md)。修改这些归档代码前应复制到独立实验目录，以保留原证据记录。
