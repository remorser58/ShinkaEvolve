# ShinkaEvolve — 概览与入门

[English](https://github.com/remorser58/ShinkaEvolve/blob/main/README.en.md) · [日本語](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/ShinkaEvolve/blob/main/README.zh-CN.md)

ShinkaEvolve 将 LLM 生成的程序修改、进化搜索和评估器反馈结合起来，探索科学计算代码的改进方案。

这是此分支的简要指南，并非原 README 的完整翻译。

本仓库是以下项目的公开分支: [SakanaAI/ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve).

## 主要功能

- 维护程序种群和经过评估的解档案。
- 在本地或 Slurm 上评估候选程序，并配置并发任务。
- 通过命令行、Python 运行器和 WebUI 配置并查看进化过程。

## 开始使用

下面的命令安装上游的 PyPI 发行包。开始进化运行前，请按 docs/getting_started.md 准备提供商凭据、初始程序和评估器。

```sh
pip install shinka-evolve
shinka_launch --help
```

## 运行条件与范围

需要 Python 3.10+，包元数据将项目标记为 Alpha。结果是否有用取决于验证器、评价指标、模型和计算预算；生成候选程序本身并不构成正确性证明。

## 常见问题

### 适合哪些任务？

适合能够提供可运行初始程序，以及衡量正确性或有效目标的评估器的任务。examples 和 core_concepts 指南介绍了这些要求。

### 安装包名和 Python 导入名相同吗？

发行包名是 shinka-evolve，Python 模块名是 shinka，运行器是 ShinkaEvolveRunner。

## 原始文档

- [README.md](https://github.com/remorser58/ShinkaEvolve/blob/main/README.md)
- [docs/getting_started.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/getting_started.md)
- [docs/core_concepts.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/core_concepts.md)
- [docs/configuration.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/configuration.md)
- [LICENSE](https://github.com/remorser58/ShinkaEvolve/blob/main/LICENSE)

参考源码版本: [a81940026ef8](https://github.com/remorser58/ShinkaEvolve/commit/a81940026ef841113676b081090318b26a6a89b5).
