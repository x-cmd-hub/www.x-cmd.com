---
url: /ja/mod/codex.md
---
# x codex

codex は OpenAI が開発した、ターミナルベースの AI プログラミングアシスタントです。

OpenAI API に接続し、ローカルのコードベースを理解して、シェルコマンドを実行し、パッチを生成し、対話形式のプロンプトを通じて開発作業を支援します。

安全な実行、承認戦略、コンテキストに応じたコード理解に対応しており、強力な AI アシスタントを直接ターミナルに提供することで開発者体験を向上させます。

プロジェクト: https://github.com/openai/codex

## 使用例

対話チャットモードを開始します

```sh
x codex
```

自然言語のプロンプトでコードを生成します

```sh
x codex e "用 Rust 实现冒泡排序"
```

自然言語で記述されたコマンドを実行します

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

指定した API キーで Codex にログインします

```sh
x codex login --api-key "OPENAI_API_KEY"
```

特定のモデルで Codex を実行します

```sh
x codex --model gpt-4.1
```

生成されたコマンドを読み取り専用サンドボックスで実行します

```sh
x codex --sandbox read-only
```

フルオートモードを有効にします（失敗したときのみ承認を求めます）

```sh
x codex --full-auto
```

ウェブ検索を有効にして最新の Rust 非同期ライブラリを問い合わせます

```sh
x codex --search "最新的 Rust async 库"
```

skill 仕組みをユーザーレベルの Codex 環境に注入します

```sh
x codex skill
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x codex deepseek](/ja/mod/codex/deepseek.md) | codex を起動して DeepSeek モデルに接続します。 |
| [x codex kimi](/ja/mod/codex/kimi.md) | codex を起動して kimi k2 モデルに接続します。 |
| [x codex zhipu](/ja/mod/codex/zhipu.md) | codex を起動して zhipu モデルに接続します。 |
| [x codex minimax](/ja/mod/codex/minimax.md) | codex を起動して MiniMax モデルに接続します。 |
| [x codex doubao](/ja/mod/codex/doubao.md) | codex を起動して doubao モデルに接続します。 |
| [x codex skill](/ja/mod/codex/skill.md) | ユーザーレベルの Codex で skill 仕組みを管理します |
