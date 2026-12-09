# ShinkaEvolve — 概要と使い方

[English](https://github.com/remorser58/ShinkaEvolve/blob/main/README.en.md) · [日本語](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ja.md) · [한국어](https://github.com/remorser58/ShinkaEvolve/blob/main/README.ko.md) · [简体中文](https://github.com/remorser58/ShinkaEvolve/blob/main/README.zh-CN.md)

ShinkaEvolve は、LLM によるプログラム変更、進化的探索、評価器からのフィードバックを組み合わせ、科学計算コードの改善候補を探索するフレームワークです。

このフォークの概要です。既存 README 全文の翻訳ではありません。

このリポジトリは次のプロジェクトの公開フォークです: [SakanaAI/ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve).

## 主な機能

- プログラムの集団と評価済み解のアーカイブを管理します。
- 候補をローカルまたは Slurm で評価し、同時実行数を設定できます。
- CLI、Python ランナー、WebUI で探索を設定し、実行結果を確認できます。

## 始め方

次のコマンドは上流の PyPI 配布パッケージを導入します。探索を始める前に docs/getting_started.md に従って、プロバイダーの認証情報、初期プログラム、評価器を用意してください。

```sh
pip install shinka-evolve
shinka_launch --help
```

## 動作条件と範囲

Python 3.10 以降が必要です。パッケージ情報では Alpha とされています。結果の有用性は検証器、評価指標、モデル、計算予算に依存し、生成された候補だけでは正しさの証明になりません。

## よくある質問

### どのような課題に向いていますか。

実行可能な初期プログラムと、正しさや意味のある目的関数を測る評価器を用意できる課題です。examples と core_concepts のガイドに説明があります。

### パッケージ名と Python の import 名は同じですか。

配布名は shinka-evolve、Python モジュール名は shinka です。ランナーは ShinkaEvolveRunner です。

## 元のドキュメント

- [README.md](https://github.com/remorser58/ShinkaEvolve/blob/main/README.md)
- [docs/getting_started.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/getting_started.md)
- [docs/core_concepts.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/core_concepts.md)
- [docs/configuration.md](https://github.com/remorser58/ShinkaEvolve/blob/main/docs/configuration.md)
- [LICENSE](https://github.com/remorser58/ShinkaEvolve/blob/main/LICENSE)

参照したソース: [a81940026ef8](https://github.com/remorser58/ShinkaEvolve/commit/a81940026ef841113676b081090318b26a6a89b5).
