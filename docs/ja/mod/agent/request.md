---
url: /ja/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

単発の非インタラクティブ AI タスク — プロンプトを送信した後、コマンドを自動実行し、ファイルを編集して終了する


::: tip request と job の選択:
- request: 一回限りの質問応答, 例: "explain code", "generate regex"


- job: 自動反復で実行する複雑な長期タスク, 例: "refactor entire module"
:::

::: tip セキュリティと権限に関する警告:
`x agent request` は無人実行用に設計されており、AI ツールの自動実行権限を内部的に有効化します:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi など: 対応する yolo / auto-approve モード



つまり AI はコマンドの実行、ファイルの読み書き、コードの変更を**確認なしに**行います。



分離環境、コンテナ、CI、バックアップ済みのローカルプロジェクトでのみ使用することを推奨します。
:::


## 使用例

例: 一回限りの質問応答 — コードを解説

```sh
x agent request "Explain this code"
```

例: 特定の AI ツール + コードファイルを添付してレビュー

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

例: 複数ファイルを添付して API ドキュメントを生成

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

例: コンテンツを生成してファイルに保存 (強制上書き)

```sh
x agent request --output result.md --overwrite "Write a README"
```

例: JSON 出力を要求してスクリプト解析しやすくする

```sh
x agent request --json "List all exported functions in this module"
```

例: 作業ディレクトリをバインドし、AI がプロジェクトファイルを読み書き可能

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

例: 簡単な変換タスク, 思考をスキップしてトークンを節約

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

例: 読み取り専用モードでコード解析、ファイル変更とコマンド実行を禁止

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

例: ファイルの読み書きは許可、コマンド実行は禁止

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

例: パイプ入力 + AI による分析

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## 使用方法

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | プロンプトの内容、自然言語でのタスク記述をサポート |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--harness` |  | AI ツールを指定（デフォルト設定を上書き） |
| `-f`, `--file` |  | ファイルをプロンプトに添付; ファイルの内容がプロンプトに注入される (複数回使用可能) |
| `-o`, `--output` |  | AI の応答を指定ファイルに保存; --overwrite と併用で強制上書き |
| `--tool` |  | AI の実行可能範囲を粗粒度で制限。デフォルトの all は制限なし。

x-chat と claude の harness のみサポート、その他の harness は警告付きで無視します。

利用可能な値:
- all: 制限なし（デフォルト）、各 harness の元の自動実行権限を維持
- read-only: 読み取り/検索のみ（ファイル読み取り、grep/glob、ウェブ検索）、ファイル変更とコマンド実行は禁止
- read-write: read-only + ファイルの読み書き可、コマンド実行は禁止 |
| `--stdout-file` |  | AI 実行中の標準出力をファイルにキャプチャ |
| `--stderr-file` |  | AI 実行中のエラー出力をファイルにキャプチャ |
| `--timeout` |  | リクエストのタイムアウト（秒）、0 はタイムアウトなし |
| `--workspace` |  | 作業ディレクトリをバインドし、状態メモリを有効化; AI はそのディレクトリで状態ファイルを作成/読み取り可能 |
| `--session-desc` |  | 現在のセッションの説明をカスタマイズ |
| `--reference-workspace` |  | 外部 workspace を読み取り専用コンテキストとして参照; 外部ディレクトリは変更されない |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--overwrite` | 既存の出力ファイルを強制上書き (--output と併用) |
| `--debug` | 生の JSON とイベントログを出力して問題を調査 |
| `--json` | AI に JSON 形式の出力を要求してスクリプトで解析しやすくする |
| `--pipe` | パイプ/標準入力から内容を読み取りプロンプトに追加 |
| `--new-workspace-session` | workspace をバインドするが、request ごとに新しいセッションを作成 |
| `--no-thinking` | AI の思考プロセスをスキップして結果を直接出力 (トークン節約) |
