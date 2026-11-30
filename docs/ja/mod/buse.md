---
url: /ja/mod/buse.md
---
# x buse

browser-use は、AI を介して自然言語でブラウザを操作し、複雑なコードを書かずにユーザーの指示を自動的にブラウザ操作に変換できるようにします。

プロジェクト出典: https://github.com/browser-use/browser-use


::: tip 少なくとも 1 つ有効な AI モデルの API キー（OpenAI、Gemini、Grok、DeepSeek など）が必要であり、使用前にキーを設定しておく必要があります。例:
- 設定コマンドを使う場合:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- 環境変数を設定する場合:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## 使用例

自然言語のコマンドでブラウザを操作できるインタラクティブなターミナル UI を起動します

```sh
x buse
```

対話形式のプロンプトで buse モジュールの設定を初期化する

```sh
x buse --init
```

対話モードに入らずに単一のタスクをそのまま実行する

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

GPT モデルの使用を指定する

```sh
x buse --model gpt-5-mini
```

## 使用方法

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--model` |  | 使用するモデル（例: gpt-4o、gemini-2.0-flash） |
| `--window-width` |  | ブラウザウィンドウの幅 |
| `--window-height` |  | ブラウザウィンドウの高さ |
| `--user-data-dir` |  | Chrome のユーザーデータディレクトリのパス |
| `--profile-directory` |  | ユーザーデータディレクトリ内のどのプロファイルを使うかを指定する |
| `--cdp-url` |  | CDP URL 経由で既存の Chrome インスタンスに接続する |
| `--prompt`, `-p` |  | prompt パラメータで単一のタスクを実行する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--debug` | 詳細な起動ログを有効にする |
| `--headless` | ヘッドレスモードでブラウザを起動する |
| `--mcp` | MCP サーバーとして実行する（stdin/stdout で JSON RPC を公開） |
| `--version` | browser-use のバージョンを表示する |
| `--install` | browser-use、Chromium ブラウザ、および必要なすべてのシステム依存関係をインストールします。 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x buse init](/ja/mod/buse/init.md) | 対話型プロンプトで buse モジュールの設定を初期化する |
| [x buse cfg](/ja/mod/buse/cfg.md) | buse モジュールの設定ファイルと環境設定を管理する |
| [x buse cur](/ja/mod/buse/cur.md) | 現在の buse セッションの既定値を管理する |
