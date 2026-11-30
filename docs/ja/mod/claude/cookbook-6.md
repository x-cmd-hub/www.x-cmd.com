---
url: /ja/mod/claude/cookbook-6.md
---

# Claude Code OpenRouter マルチモデルゲートウェイ チュートリアル - x claude openrouter 設定ガイド

[OpenRouter](https://openrouter.ai) は、Anthropic、OpenAI、Google、Meta、DeepSeek といったベンダーの数百のモデルを、OpenAI 互換の単一インターフェースの下にまとめ上げる統一 LLM API ゲートウェイです。このチュートリアルでは `x claude openrouter` との結合手順を一通り確認します。

## 🚀 クイックスタート

全体の流れは 3 ステップだけです: Key を取得する → 設定を初期化する → Claude Code を起動する。

::::ol
:::li OpenRouter の API Key を取得する
[openrouter.ai/keys](https://openrouter.ai/keys) へアクセスして登録し、新しい API Key を作成します。利用量と利用枠を後から用途別に管理できるように、Claude Code 専用の Key を用意しておくのがおすすめです。
:::

:::li OpenRouter を設定する
コマンド 1 つで対話式のセットアップに入ります:
```bash
x openrouter init
```
すると、さっき取得した API Key を貼り付けるよう求められ、同時に既定のプライマリモデルとサブエージェントモデルも指定できます。セットアップが完了すると、x-cmd は Key とエンドポイント、既定のモデルを環境変数へ安全に書き込み、`x claude openrouter` やその他の OpenRouter 関連モジュールがそこから読み取れるようにします。

![1](/ja/image/mod/claude.4_1.webp)
:::

:::li Claude Code を起動する
初期化が終わったら、ターミナルで次を実行します:
```bash
x claude openrouter
```
x-cmd は次の環境変数を Claude Code のプロセスへ自動的に設定します:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — リクエストを OpenRouter ゲートウェイへ振り分ける
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — 公式の認証を置き換える
- `ANTHROPIC_MODEL` — 起動時に使う既定のプライマリモデル
- `ANTHROPIC_SMALL_FAST_MODEL` — サブエージェントが使う軽量モデル

起動したあとは、これまでと同じように Claude Code と対話できます。ファイルの読み書き、コード検索、ターミナルコマンド、Agent Skills などの機能は、バックエンドの切り替えによって影響を受けません。
:::
::::

## 🧠 Claude Code の途中でモデルを切り替える

OpenRouter ゲートウェイの本当の価値は「1 つのエンドポイントで多数のモデル」にあります。接続した後は Claude Code を再起動せずに、基盤のモデルを切り替えられます:

- **起動前に決めておく**: `x openrouter init` のときにプライマリモデルとサブエージェントモデルを選びます。たとえば `anthropic/claude-sonnet-4.5`、`openai/gpt-5.4`、`google/gemini-2.5-pro`、`deepseek/deepseek-chat` などです。
- **実行中に切り替える**: Claude Code の会話の中で `/model` コマンドを使うと、そのセッションで使うモデルを選べます。切り替えは即座に反映されます。
- **必要に応じて使い分ける**: 同じプロジェクトでも、サブタスクごとに別のモデルを使います（たとえば設計は Claude、短い生成や軽い作業にはより安い Flash モデル）。

完全なモデルカタログは [openrouter.ai/models](https://openrouter.ai/models) にあります。価格、コンテキスト長、ツールコールの対応状況などで絞り込めます。

## ❓ よくある質問 (FAQ)

### 💸 Q1: OpenRouter を使うといくらかかりますか？

OpenRouter はトークン単位の透明な課金方式で、通常は各社の API を直接呼び出すよりコストパフォーマンスが高くなります。利用量とコストは OpenRouter のコンソールでリアルタイムに確認できます。

### 🛠️ Q2: Claude Code の元の機能に影響はありますか？

いいえ。`x claude openrouter` が差し替えるのは推論バックエンドの API エンドポイントと認証だけです。ファイル操作、コード検索、ターミナル実行、Agent Skills、MCP といったネイティブ機能はすべてそのまま残ります。

### 🚀 Q3: どのモデルが自分に合っていますか？

用途によって変わります:
- 最新の技術スタックに対応してほしい → **GPT-5**
- コード品質と設計を最優先したい → **Claude 4.5 Sonnet**
- 強い多言語対応がほしい → **Gemini Pro**
- オープンソースのエコシステムを選びたい → **Llama 3**

実際のプロジェクトでいくつかのモデルを試し、自分のワークフローに最も合う AI パートナーを探してみてください。
