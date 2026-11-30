---
url: /ja/mod/buse/cookbook-1.md
---

# 自然言語でブラウザを操作する

`x buse` は [browser-use](https://github.com/browser-use/browser-use) プロジェクト向けの拡張モジュールです。AI とコマンドラインを組み合わせ、**自然言語のコマンドがひとつあればブラウザにタスクを任せられます**。ウェブページの表示、内容の検索、スクリーンショットの撮影、フォームへの入力、画面の移動やボタンのクリックまで、すべてまかなってくれます。

::: tip
はじめて使うときは `x buse --init` を実行して、デフォルトのモデルとオプションを設定しておくとよいです
:::

## 事前準備

`x buse` を使う前に、次の条件を満たしているか確認してください:

::::ul
:::li `browser-use` とその依存関係を入れる
Python、playwright の Chrome ブラウザなどが含まれます。ローカルに `browser-use` がない場合、`x buse` が自動でインストールします。
:::

:::li AI モデルの API Key を用意する
利用可能な AI モデルの API Key が少なくとも 1 つ必要です（OpenAI、Gemini、Grok、DeepSeek など）。
:::
::::

## 基本的な使い方

### 対話式コンソールを起動する

```bash
x buse
```

対話式の TUI に入り、自然言語のコマンドを入力してブラウザを直接操作します。たとえば「OpenAI の公式サイトを開いてスクリーンショットを撮って」のような具合です。このコマンドは AI モデルが解釈し、Chrome を CDP 経由で操作してクリックやスクリーンショットなどのアクションを実行します。

### `--init` で初期設定する

はじめて使うときは、次を実行してください:

```bash
x buse --init
```

このコマンドはデフォルトのモデル、ヘッドレスモードを使うかどうか、MCP モードを有効にするかどうかを対話形式で設定します。設定内容は x-cmd の設定システムに保存され、以後の実行に使われます。

### 指定した AI モデルでタスクを実行する

```bash
x buse --model gpt-4o
```

モデルを明示しない場合、モデルは設定から読み込まれ、なければ `gemini-2.0-flash` が使われます。

`--model` で他のモデル名も指定できます（対応する API Key を設定済みである場合）:

::::ul
:::li `gpt-4o`
OpenAI のモデル
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Google のモデル
:::

:::li `deepseek-coder`
DeepSeek のモデル
:::
::::

## 単一のタスクをそのまま実行する（プロンプトモード）

対話式の画面を飛ばして、タスクのコマンドを直接コマンドラインに書くこともできます:

```bash
x buse -p "'Python デコレータの使い方' を検索して結果の 1 ページ目をスクリーンショット"
```

これは自動的に次のことを行います:

::::ol
:::li ブラウザを起動する
:::

:::li 検索を実行する
:::

:::li 検索結果を探してスクリーンショットを撮る
:::

:::li ファイルをローカルディレクトリに保存する
:::
::::

## 発展的な機能

### ブラウザをヘッドレスモードで実行する

ブラウザをヘッドレスモードで動かします:

```bash
x buse --headless
```

::: tip
ヘッドレスモードは自動化タスク、CI 環境、サーバー上でのスクリプト実行に向いています
:::

### システム連携に MCP モードを使う

MCP（Machine Command Protocol）モードは、標準入出力（stdin/stdout）経由で JSON-RPC インターフェースを公開します。

これにより `x buse` を次のような大きなシステムに組み込めます:

::::ul
:::li バックエンドサービスとの連携
:::

:::li Web のコントロールパネルへのアクセス
:::

:::li VS Code プラグインや GUI フロントエンドへの組み込み
:::
::::

MCP モードを起動します:

```bash
x buse --mcp
```

stdin から標準的な JSON-RPC リクエストを送れます。たとえば:

```json
{
  "method": "run",
  "params": {
    "prompt": "GitHub を開いてスクリーンショットを撮って"
  }
}
```

### ブラウザパラメータのカスタマイズ

ウィンドウサイズ、ユーザープロフィールのディレクトリなどをカスタマイズできます:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

すでに起動している Chrome に接続することもできます（デバッグポートを有効にする必要があります）:

```bash
x buse --cdp-url http://localhost:9222
```

## シェルスクリプトと組み合わせる

`x buse -p` の形式を使えば、bash スクリプトに簡単に組み込めます:

```bash
#!/bin/bash

keyword="$1"

x buse -p "$keyword を検索して最初の結果をスクリーンショット"
```

`screenshot.sh` として保存したら、次を実行します:

```bash
chmod +x screenshot.sh
./screenshot.sh "linux command cheat sheet"
```

## 設定管理とモデルの API Key

モデルごとに API Key を個別に設定できます:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

現在の設定を確認します:

```bash
x buse --cur
```

デフォルトのモデルを変更します:

```bash
x buse --cfg set model=gpt-4o
```

## よくある質問と対処

::::ul
:::li API Key の入力を促されたら？
`OPENAI_API_KEY` 環境変数を設定したか、`x xxx --cfg set apikey` でキーを設定したかを確認してください。
:::

:::li スクリーンショットやクリックができない？
ページの読み込みが途中で止まっている、または CDP の呼び出しに失敗している可能性があります。ヘッドレスモードなしで実行して様子を見てください:

```bash
x buse --headless
```
:::
::::
