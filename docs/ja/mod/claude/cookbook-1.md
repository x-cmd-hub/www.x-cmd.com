---
url: /ja/mod/claude/cookbook-1.md
---

# Claude Code クイックスタートガイド - x claude チュートリアル

このガイドを読めば数分で x claude の主な機能を把握し、Claude Code をすぐに使い始められます。インテリジェントな AI コーディングエージェントの能力を体験してみてください。

## 1. ハードルはゼロ！Claude Code を自動インストールして起動

**Claude Code を手作業でインストールする必要はありません**。x claude コマンドを実行すると、x-cmd が現在の環境に Claude Code がすでに入っているかを自動で判別します。
まだ入っていない場合は、x-cmd が自動でダウンロード・インストール・設定まで済ませてくれるので、手作業は一切不要です。Node.js を自分で用意したり、依存関係を扱ったりする必要もありません。

## 2. モデルも自由！Claude、DeepSeek、Gemini、ChatGPT、Kimi、GLM などの AI モデルをつなぐ

### Claude の公式モデルをつなぐ

Claude Code は初期設定で Anthropic の Claude 系モデル（Claude Sonnet 4.5、Claude Opus 4.1 など）を使います。これらのモデルを使うには Claude アカウントへのログインが必要です。

- ログイン方法: 初めて x claude を実行すると、ログインの案内が自動で表示されます。どちらを選んでも構いません:
    * Claude.ai アカウント（推奨）: 個人のサブスク利用向け。Claude.ai のアカウントでログインするだけで、追加の設定は不要です。
    * Claude Console アカウント: 開発者や企業向け。API Key でログインし、実際の使用量に応じて課金されるため、支払い方法にゆとりがあり、利用量の上限もより多く設定できます。

![1](/ja/image/mod/claude.1_1.webp)

ログインが終わると、認証情報は自動的に暗号化してローカルに保存されます。その後の利用でログインをやり直す必要はなく、システムが保存済みの認証情報を自動で読み込みます。

### DeepSeek/Gemini など他のモデルをつなぐ

Claude 系モデルに加えて、x claude は他の AI モデルも Claude Code のバックエンドとしてつなげられます。

たとえば、Claude Code を DeepSeek モデルに切り替えるのは簡単です:
```bash
x deepseek init
x claude ds
```

![2](/ja/image/mod/claude.1_2.webp)

上のコマンドを実行すると、Claude Code は自動的に DeepSeek モデルを使って対話し、プログラミングの補助をします。同様に、必要に応じて Gemini、Kimi、Zhipu などのモデルもつなげられます。

モデル接続の詳しい方法は、対応するドキュメントを参照してください:
- [GLM モデルをつなぐ](/ja/mod/claude/cookbook-2.md)
- [DeepSeek モデルをつなぐ](/ja/mod/claude/cookbook-5.md)

## 3. ターミナルの裏技！Claude Code の対話で x-cmd を呼ぶ

Claude Code にはターミナルコマンド実行機能が組み込まれています。対話の中で `x` コマンドを直接呼び出して、システム操作やスクリプトを実行できます。具体的な手順は次のとおりです:

![3](/ja/image/mod/claude.1_3.webp)

1. Claude Code の対話で `!` キーを使い Bash モード（Bash mode）に切り替えます。
2. そのまま入力欄に実行したい `x` コマンド（たとえば `x ip` コマンド）を続けて入力し、Enter を押します。Claude Code が端末環境でコマンドを実行し、出力を自動的に対話のコンテキストに取り込んで、さらに解析・整形・後処理を行います。

x-cmd を対話に書いておけば、Claude Code 側から自分からコマンドラインを呼び出して作業させることもできます:

```bash
> x-cmd を使ってネットワークインターフェースの情報を取得して解析する
```

Claude Code は指示からコマンドを生成し、実行して、構造化された結果を返します。

## 4. AI スキルを拡張する！x-cmd で Claude の Agent Skills を管理する

Claude Code は Agent Skills の仕組みに対応しているので、Skills を拡張することで、Claude Code が特定の複雑なタスクをよりうまく処理できます。たとえば、ブランドのガイドラインに沿って技術文書を書く、高度なデータ分析を行う、ベストプラクティスに沿ってコードをレビューする、といった処理です。これらの Skills は `x claude` モジュールの `skill` コマンドで管理できます。以下に代表的な使い方を挙げます:

1. 利用可能な専門スキル（Skills）を調べる: `x claude skill ll` コマンドで、**x-cmd プラットフォームとコミュニティ**が共有している Agent Skills の一覧を調べられます。
2. Claude Code に専門スキルを追加する: 必要なスキルが決まったら、`x claude skill use` コマンドでリモートリポジトリやローカルパスからすばやく導入できます。

![4](/ja/image/mod/claude.1_4.webp)

> 重要: インストールが完了したら、Claude Code を必ず再起動してください。新しい Agent Skills が正しく読み込まれ、有効化されます。

`x claude skill` については、次の記事を参照してください:
- [x claude skill - AI エージェントの専門スキル管理](/ja/mod/claude.md)
