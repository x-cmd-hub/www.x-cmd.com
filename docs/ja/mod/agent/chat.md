---
url: /ja/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

セッション再利用と workspace バインドをサポートするインタラクティブな AI 対話を起動する


::: tip chat はインタラクティブな対話モードで、AI ツールのネイティブインターフェースを起動します
複数ターンのやり取り、段階的な確認、リアルタイムな探索に適しています
:::

::: tip
--workspace は作業ディレクトリをバインドし、AI はそのディレクトリで起動して AGENTS.md を読みます

--reference-workspace は外部 workspace を読み取り専用コンテキストとして参照します
:::


## 使用例

例: インタラクティブな AI チャットを開始する

```sh
x agent chat
```

例: workspace 内でチャットを開始する

```sh
x agent chat --workspace ./myproject
```

例: 思考モードを無効にしてトークンを節約する

```sh
x agent chat --no-thinking
```

## 使用方法

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | オプションの初期プロンプト内容。インタラクティブなインターフェースに入る前に送信される |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--harness` |  | AI ツールを指定する（デフォルト設定を上書き） |
| `-f`, `--file` |  | 初期プロンプトにファイルを添付する（複数回使用可能） |
| `--workspace` |  | 作業ディレクトリをバインドする。AI はそのディレクトリで起動しコンテキストを読み込む |
| `--reference-workspace` |  | 外部 workspace を読み取り専用コンテキストとして参照する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--pipe` | stdin/パイプから内容を読み取り、初期プロンプトに追加する |
| `--no-thinking` | AI の思考プロセスをスキップして結果を直接出力する（トークンを節約） |
