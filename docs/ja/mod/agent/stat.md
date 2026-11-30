---
url: /ja/mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[実験的] AI agent のセッションログからターンごとのコストと効率の統計を抽出する


::: tip ⚠️ 実験的機能
コマンド名、サブコマンド構造、出力フィールドの形式は将来のバージョンで変更される可能性があります — 本番スクリプトでの使用は避けてください。

フィードバック: https://github.com/x-cmd/x-cmd
:::

::: tip stat は AI エージェントのセッションログから turn 単位の構造化統計を抽出し、コスト集計と効率評価に使います。
1 ターン = ユーザーがメッセージを送信してから AI が完全な応答を終えるまで（ツール呼び出しループを含む）。

各ターンは 12 フィールドを出力: input/output/thinking/cache のトークン数、API 呼び出し回数、人間の待機時間、human_ratio、human_message（人間の入力テキスト、タスク種別で集約するための意味的アンカー）など。
:::

::: tip 出力フォーマットは用途別に選択：
text   人間向け: 要約 + モデル別使用状況 + 参照 turn + 異常 + ハイライト（デフォルト）

  brief  人間向け・コンパクト: 1画面要約 + 異常ラベル付け + トレンド、ターミナル/チャットウィンドウ向け

  tsv    AI エージェント向け: ヘッダー + タブ区切り、turn ごと全フィールド、awk/Excel 用

  json   AI エージェント向け: JSON 配列、turn ごと全フィールド、jq/スクリプト用
:::

::: tip セッションの特定方法は 2 つ（排他）:
&lt;file&gt;          JSONL ファイルパスを直接指定

  --session-id    セッション UUID を指定、~/.claude/projects/ 下を自動検索

                  cwd に対応する project ディレクトリを優先し、見つからなければ全体をスキャン
:::

::: tip
コスト推定の単位は CNY。組み込みの価格表は Claude / DeepSeek / GLM / MiniMax の主流モデルをカバーします。
:::

::: tip cross サブコマンドはクロスセッション統計を提供 — 複数セッションの JSONL を一度に解析し、turn 単位のデータを出力します。
parse の列に加えて session_id 列（トレース用）を追加、tsv / json のみ対応（text / brief は不可）。

AI エージェントは tsv 出力を受け取り、human_message でタスク分類してから awk で集約します。

セッション選択: --session-id id1,id2,...（特定のセッション）または --all（全セッション、--since / --until / --project フィルタ任意）。
:::

::: tip
pricing サブコマンドは組み込みのモデル価格表を出力します（CNY/百万トークン）。AI エージェントは pricing を呼んで単価を取得し、cross のトークンデータを掛けてコストを推定します。
:::


## 使用例

例: UUID で Claude Code セッションを解析（人間が読めるレポート）

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

例: パスで JSONL ファイルを解析

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

例: AI エージェントのコンテキスト用にコンパクトな要約

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

例: Excel/awk 処理用に TSV をエクスポート

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

例: 全ターンを表示（デフォルトでは参照されたもののみ）

```sh
x agent stat parse claude --session-id <uuid> --all
```

例: クロスセッション統計 — 過去30日間の全ターンを TSV で取得、AI エージェントが human_message でタスク集約

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

例: クロスセッション統計 — 複数セッション UUID を指定、JSON 出力

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

例: クロスセッション統計 — プロジェクトでフィルタ、awk でモデル別集約

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

例: 組み込みモデル価格表を出力（CNY/百万トークン）、AI エージェントのコスト計算用

```sh
x agent stat pricing --format tsv
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | AI エージェントのセッションログを解析し、ターン単位の統計を抽出する |
| [x agent stat cross](#x-agent-stat-cross) | クロスセッション統計 — 複数の Claude Code セッションを session_id 列付きの単一のターン単位データストリームに解析、AI エージェントが human_message でタスク集約するためのもの |
| [x agent stat pricing](#x-agent-stat-pricing) | 組み込みモデル価格表を出力（CNY/百万トークン）、AI エージェントのクロスセッションコスト計算用 |


### x agent stat parse

AI エージェントのセッションログを解析し、ターン単位の統計を抽出する


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Claude Code セッション JSONL ファイルを解析する |


### x agent stat parse claude

Claude Code セッション JSONL ファイルを解析する


- **使用例**:

例: UUID で解析（最も一般的、ファイルを自動特定）

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

例: ファイルパスで解析

```sh
x agent stat parse claude ./session.jsonl
```

例: AI 向けコンパクト要約

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

例: JSON 出力 + jq でターンごとのモデルを抽出

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

例: 増分解析（最初の 1MB をスキップ）

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

例: 全ターンを表示（housekeeping 含む）

```sh
x agent stat parse claude --session-id <uuid> --all
```

例: 共有・エクスポート時に人間の入力（コード、シークレットなど）を隠す

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **使用方法**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Claude Code セッション JSONL ファイルのパス（--session-id の代替） |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--session-id` |  | Claude Code セッション UUID、~/.claude/projects/ 下を自動検索（&lt;file&gt; の代替） |
| `--offset` |  | 増分解析用のバイトオフセット（処理済みバイトをスキップ） |
| `--format` |  | 出力形式 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--all` | 詳細テーブルに全ターンを表示（デフォルトでは異常/ハイライトから参照されたもののみ） |
| `--no-human-message` | human_message フィールドを抑制（tsv は空セル、json は null、列/フィールド構造は変わらない）。共有・エクスポート時に使用 — 人間の入力にはコード、シークレット、業務テキストが含まれる場合があります。 |


### x agent stat cross

クロスセッション統計 — 複数の Claude Code セッションを session_id 列付きの単一のターン単位データストリームに解析、AI エージェントが human_message でタスク集約するためのもの


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | 複数の Claude Code セッション JSONL ファイルを解析し、session_id 付きのターン単位統計を出力。tsv / json のみ対応（人間向けレポートなし）、AI エージェントの利用を想定。 |


### x agent stat cross claude

複数の Claude Code セッション JSONL ファイルを解析し、session_id 付きのターン単位統計を出力。tsv / json のみ対応（人間向けレポートなし）、AI エージェントの利用を想定。


- **使用例**:

例: 過去30日間の全ターンを TSV で、AI エージェントが human_message でタスク集約

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

例: 複数セッションを JSON で

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

例: プロジェクト + 時間でフィルタ

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

例: 共有時に人間の入力を隠す

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **使用方法**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--session-id` |  | カンマ区切りのセッション UUID（--all の代替） |
| `--since` |  | Unix エポック秒。最初のタイムスタンプがこの値以上のセッションのみ（--all が必要） |
| `--until` |  | Unix エポック秒。最初のタイムスタンプがこの値未満のセッションのみ（--all が必要） |
| `--project` |  | プロジェクトディレクトリ名で完全一致フィルタ（--all が必要）。ディレクトリ名 = ~/.claude/projects/ 直下のサブディレクトリ（cwd の / を - に置換） |
| `--format` |  | 出力形式（tsv / json のみ、text / brief は非対応） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--all` | ~/.claude/projects/ 下のすべてのセッションを含める（--session-id の代替） |
| `--no-human-message` | human_message フィールドを抑制（tsv は空セル、json は null、列/フィールド構造は変わらない）。共有・エクスポート時に使用 — 人間の入力にはコード、シークレット、業務テキストが含まれる場合があります。 |


### x agent stat pricing

組み込みモデル価格表を出力（CNY/百万トークン）、AI エージェントのクロスセッションコスト計算用


- **使用例**:

例: 価格表を TSV で出力、awk または AI エージェントの参照用

```sh
x agent stat pricing --format tsv
```

例: 価格表を JSON で出力

```sh
x agent stat pricing --format json
```

- **使用方法**:

```sh
x agent stat pricing [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--format` |  | 出力形式 |
