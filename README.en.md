# ShinkaEvolve — Overview and getting started

[English](https://github.com/remorser58/ShinkaEvolve/blob/main/README.en.md) · [日本語](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/ShinkaEvolve/blob/main/README.zh-CN.md)

ShinkaEvolve combines LLM-generated program changes with evolutionary search and evaluator feedback to explore and improve scientific code.

This is a concise guide to this fork, not a full translation of the original README.

This repository is a public fork of: [SakanaAI/ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve).

## What it does

- Maintain populations of programs and archives of evaluated solutions.
- Evaluate candidates locally or with Slurm and configure concurrent jobs.
- Use command-line tools, a Python runner and a WebUI to configure and inspect evolution runs.

## Getting started

The command below installs the upstream PyPI distribution. Follow docs/getting_started.md for provider credentials, an initial program and an evaluator before starting an evolution run.

```sh
pip install shinka-evolve
shinka_launch --help
```

## Requirements and scope

Python 3.10+ is required. The package metadata marks the project as Alpha. Useful results depend on the task's verifier, evaluation metric, model and compute budget; a generated candidate is not a correctness proof.

## Questions and answers

### Which tasks fit this framework?

Tasks with a runnable initial program and an evaluator that measures correctness or a meaningful objective. The examples and core-concepts guide explain that contract.

### Are the package name and Python import the same?

The distribution is shinka-evolve; the Python module is shinka. The runner is ShinkaEvolveRunner.

## Source documentation

- [README.md](https://github.com/remorser58/ShinkaEvolve/blob/main/README.md)
- [docs/getting_started.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/getting_started.md)
- [docs/core_concepts.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/core_concepts.md)
- [docs/configuration.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/configuration.md)
- [LICENSE](https://github.com/remorser58/ShinkaEvolve/blob/main/LICENSE)

Source baseline: [a81940026ef8](https://github.com/remorser58/ShinkaEvolve/commit/a81940026ef841113676b081090318b26a6a89b5).
