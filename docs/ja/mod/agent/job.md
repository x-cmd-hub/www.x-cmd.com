---
url: /ja/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

長期反復タスクを管理する（作成、実行、監視、停止）


::: tip job ワークフローの解説:
1. run がタスクを作成し、AI が実行計画を自動生成して反復実行します
2. 各反復で AI は1つのサブタスクを実行し、進捗を更新します
3. すべてのサブタスクが完了するか max-iterations に達したら停止し、DONE.md を生成します
4. status でいつでも進捗を確認し、stop で強制終了できます



init、iter、exec は内部実装です。ユーザーは run を通じてタスクを作成します。
:::

::: tip job-id の使用ヒント:
- カスタム ID: `x agent run --job-id fix-bug-123 "Fix login"`
- コマンド間の追跡: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- デフォルト ID: タイムスタンプ形式（例: 260527_193035）
:::

::: tip 出力形式の選択:
- デフォルト（tty）: 操作を選択できるインタラクティブなテーブル
- --tsv: タブ区切り、CLI でのフィルタリングに適している `x agent job ls --active | grep error`
- --yml: YAML 構造化、AI の解析やスクリプト処理に適している
- --csv: カンマ区切り、Excel などと互換性あり
:::


## 使用例

例: タスクを作成して実行し、完了まで自動反復する

```sh
x agent run "Refactor authentication module"
```

例: job-id と反復上限を指定し、追跡しやすくする

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

例: アクティブなタスクの YAML リスト（AI が解析可能）

```sh
x agent job ls --yml --active
```

例: タスクの完全な状態を表示（ファイルリストと実行状態を含む YAML）

```sh
x agent job status --job-id auth-fix --yml
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | すべてのタスクを複数の形式とフィルターで一覧表示する |
| [x agent job status](#x-agent-job-status) | 単一タスクの詳細な状態を表示（進捗、反復、ファイル、実行状態）。

tty ではカラー表示、--yml では純粋な構造化データ。 |
| [x agent job run](#x-agent-job-run) | 事前定義された agent 設定でタスクを実行し、プロンプトを自動構築して実行する。 |
| [x agent job stop](#x-agent-job-stop) | 指定したタスクのバックグラウンドプロセスを停止する（タスク状態は保持される） |
| [x agent job retry](#x-agent-job-retry) | 既存のタスクを再実行し、説明と設定を保持し、古い実行状態をクリアする |
| [x agent job rm](#x-agent-job-rm) | 指定したタスクのディレクトリを削除（実行中のタスクは先に停止が必要） |


### x agent job ls

すべてのタスクを複数の形式とフィルターで一覧表示する


- **使用例**:

例: 端末では対話選択、それ以外は TSV 出力

```sh
x agent job ls
```

例: アクティブなタスクの YAML リスト（AI が読みやすい）

```sh
x agent job ls --active --yml
```

例: 完了したタスクを CSV エクスポート

```sh
x agent job ls --completed --csv > done.csv
```

例: 失敗したタスクの YAML リスト

```sh
x agent job ls --failed --yml
```

例: カスタムディレクトリのタスクを表示

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **使用方法**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--job-dir` |  | ジョブの親ディレクトリを指定（デフォルト ~/.x-cmd/data/agent/job/） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--active` | アクティブなタスクのみ表示（PLAN.md あり、DONE.md なし） |
| `--completed` | 完了したタスクのみ表示（DONE.md あり） |
| `--failed` | 失敗したタスクのみ表示（ERROR.md があるか終了コードが 0 以外） |
| `--csv` | CSV 形式（Excel へのインポートに適している） |
| `--tsv` | TSV 形式（非 tty のデフォルト、パイプ処理に適している） |
| `--yml` | YAML 形式（構造化されており、AI の解析やスクリプト処理に適している） |
| `--app` | インタラクティブアプリモード（tty でデフォルト、クリックで表示/削除） |


### x agent job status

単一タスクの詳細な状態を表示（進捗、反復、ファイル、実行状態）。

tty ではカラー表示、--yml では純粋な構造化データ。



::: tip status の出力フィールド説明:
- job/jobdir: タスク ID と完全なディレクトリパス
- status: タスク状態 (active/completed/failed/interrupted/unknown)
- running: バックグラウンドプロセスが生きているか（worker isalive で検出）
- progress: 完了率と TODO の進捗
- iteration: 現在 / 最大の反復回数
- ai: AI の状態、作業タイプ、終了シグナル、推奨事項
- stats: 変更ファイル数、テスト状態、応答数
- time: 作成と更新のタイムスタンプ
- core_files: コアファイルリスト (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md など)
- response_files: 過去の反復の応答ファイルリスト

--yml 安定フィールド: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description status の値: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **使用例**:

例: 最新タスクの状態を表示（カラー）

```sh
x agent job status
```

例: job-id を指定して YAML 出力（AI が解析可能）

```sh
x agent job status --job-id mytask --yml
```

例: ディレクトリパスで表示

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

例: 状態を取得し、AI で要約

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

例: LLM 向け最適化フォーマット（リーディングガイドと DONE.md 内容付き）

```sh
x agent job status --llms
```

- **使用方法**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タスクのディレクトリパス（位置引数、--job-dir の代替） |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--job-dir` |  | タスクのディレクトリパスを指定 |
| `--job-id` |  | タスク ID を指定（最も便利、完全なパス不要） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yml` | 純粋な YAML 出力を強制（色なし、構造化、AI 向け） |
| `--llms` | LLM 向け最適化出力（先行リーディングガイド + YAML データ + DONE.md 内容の自動埋め込み） |


### x agent job run

事前定義された agent 設定でタスクを実行し、プロンプトを自動構築して実行する。



::: tip ショートカットエイリアス: `x agent run` は `x agent job run` と同等
完全なパラメータと例については `x agent run --help` を参照
:::


- **使用方法**:

```sh
x agent job run
```

### x agent job stop

指定したタスクのバックグラウンドプロセスを停止する（タスク状態は保持される）


- **使用例**:

例: 指定したタスクを停止

```sh
x agent job stop --job-id job-260527_193035
```

例: 最初の実行中タスクを停止

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **使用方法**:

```sh
x agent job stop [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--job-id` |  | 停止するタスク ID |


### x agent job retry

既存のタスクを再実行し、説明と設定を保持し、古い実行状態をクリアする


- **使用例**:

例: 既存タスク my-task を再実行

```sh
x agent job retry --job-id my-task
```

例: 既存のプランを保持して再実行

```sh
x agent job retry --job-id my-task --keep-plan
```

- **使用方法**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--job-id` |  | 再実行するタスク ID（既に存在している必要があります） |
| `--job-dir` |  | ジョブの親ディレクトリを指定 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--keep-plan` | 既存の PLAN.md を保持し、再生成しない |
| `--max-iterations` | 再実行時の最大反復回数 |
| `--harness` | AI ハーネスを指定 |


### x agent job rm

指定したタスクのディレクトリを削除（実行中のタスクは先に停止が必要）


- **使用例**:

例: タスク my-task を削除

```sh
x agent job rm --job-id my-task
```

- **使用方法**:

```sh
x agent job rm [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--job-id` |  | 削除するタスク ID |
| `--job-dir` |  | ジョブの親ディレクトリを指定 |
