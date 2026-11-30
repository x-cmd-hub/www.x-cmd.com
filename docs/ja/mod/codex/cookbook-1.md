---
url: /ja/mod/codex/cookbook-1.md
---

# `x codex` - Codex のハードルはゼロ、コマンド 1 つで DeepSeek/Kimi/Zhipu に接続して、ターミナルをスマートなプログラミングアシスタントに変える！

このガイドがあれば、数分で x codex の主な機能を把握し、すぐに OpenAI Codex を使い始めて、インテリジェントな AI コーディングエージェントの強力な力を体験できます。

## 1. ハードルゼロ！ OpenAI Codex を自動でインストールして起動

::: tip
Codex を手動でインストールする必要はありません
:::

**Codex を手動でインストールする必要はありません**。`x codex` コマンドを実行すると、x-cmd が現在の環境に Codex が入っているかを自動で判別します。
入っていない場合は、x-cmd が自動でダウンロードしてインストールし、設定まで済ませてくれます。途中の操作は一切不要で、Node.js を自分で用意したり、依存関係を解決したりする必要もありません。

## 2. モデルは自由！ ChatGPT、DeepSeek、Kimi、Zhipu などの AI モデルに接続

### ChatGPT モデルに接続する

Codex は既定で ChatGPT 系のモデル（gpt-5-codex、gpt-5 など）を使います。これらのモデルを使うには、ChatGPT アカウントでログインするか、API Key を設定します。

ログイン方法: 初めて `x codex` を実行すると、システムがログインを促します。次のどちらかの方法を選べます:

::::ul
:::li ChatGPT アカウントでのログイン
ChatGPT Plus や Team のサブスクリプション利用者向けです。ChatGPT アカウントでログインするだけで、追加の設定は不要です
:::

:::li API Key での接続
開発者や企業向けです。実際の利用量に応じて課金され、より高い同時実行数と呼び出し枠が得られます
:::
::::

![1](/ja/image/mod/codex.1_1.webp)

ログインが終わると、認証情報は自動的に暗号化されてローカルに保存されます。次回以降の利用でログインし直す必要はなく、システムが保存済みの認証情報を読み込みます。

### DeepSeek/Kimi などのモデルに接続する

::: warning 重要なお知らせ
Codex v0.80.0 以降、Codex は Responses API のみを推論インターフェースとして使い、chat/completions API はサポートしなくなりました。対象のモデルが Responses API に未対応の場合（DeepSeek など）、次のいずれかを使ってください:

1. **バージョンのダウングレード**: `x env use codex=v0.80.0` で古いバージョンに下げます
2. **代替案**: Claude Code を対象のモデルと組み合わせて使います

関連する議論:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

ChatGPT 系モデルだけでなく、x codex は他の AI モデルを Codex のバックエンドとして接続することもできます。

たとえば、Codex を DeepSeek モデルに簡単に切り替えられます:
```bash
x deepseek init
x codex ds
```

![2](/ja/image/mod/codex.1_2.webp)

上のコマンドを実行すると、Codex は自動的に DeepSeek モデルを会話とプログラミング支援に使います。同様に Kimi、Zhipu などのモデルも必要なだけ接続できます。

::: info
より詳しいモデル接続の方法は対応するドキュメントを参照してください
:::

より詳しいモデル接続の方法は対応するドキュメントを参照してください:
- [DeepSeek モデルに接続する](/ja/mod/codex/cookbook-2.md)

## 3. AI スキルを拡張する！ x-cmd で Codex の Agent Skills を管理する

Codex は Agent Skills の仕組みに正式に対応しています。拡張した Skills を使うことで、ブランドガイドラインに沿った技術文書の作成、高度なデータ分析、ベストプラクティスに即したコードレビューといった、特定の複雑なタスクをうまく扱えるようになります。これらの Skills は `x codex` モジュールの `skill` コマンドで一元管理できます。代表的な使い方は次のとおりです:

1. 利用可能な専門スキル（Skills）を照会する: `x codex skill ll` コマンドで、**x-cmd プラットフォームとコミュニティ**で共有されている Agent Skills の一覧を取得できます。
2. Claude Code 用の専門スキルを追加する: 必要なスキルが決まったら、`x codex skill use` コマンドで、リモートリポジトリやローカルパスからすばやくインストールできます。

`x codex skill` については、次の記事をご覧ください:
- [x codex skill - AI Agent の専門スキル管理](/ja/mod/codex.md)
