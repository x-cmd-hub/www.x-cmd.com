---
url: /ja/mod/claude/session.md
---
# x claude session

ローカル Claude Code セッションを管理する

## 使用例

FZF アプリを起動してローカルセッションを対話的に閲覧・管理する (`x claude sess fz` の別名)

```sh
x claude sess
```

すべてのプロジェクトのセッションを TSV 形式で一覧表示する

```sh
x claude sess ls -a -t
```

セッションを実際に削除せずに削除のプレビューを表示する

```sh
x claude sess rm --dry-run <sessionId>
```

指定した複数のローカルセッションを削除する

```sh
x claude sess rm <sessionId-1> <sessionId-n>
```

セッションを簡潔で読みやすい形式でプレビューする

```sh
x claude sess preview <sessionId>
```

指定したセッションの内容を既定ディレクトリに抽出する

```sh
x claude sess extract --session <sessionId>
```

指定したセッションの内容を ./out ディレクトリに抽出する

```sh
x claude sess extract --session <sessionId> --output ./out
```

現在のプロジェクトのセッションデータをエクスポートする

```sh
x claude sess export
```

現在のプロジェクトのセッションデータを backup.tar.gz ファイルにエクスポートする

```sh
x claude sess export -p . -o backup.tar.gz
```

現在のプロジェクトのセッションデータをエクスポートして hub にアップロードする

```sh
x claude sess export -o -
```

backup.tar.gz からセッションデータを現在のプロジェクトにインポートする

```sh
x claude sess import backup.tar.gz
```

backup.tar.gz からセッションデータを指定したプロジェクトにインポートする

```sh
x claude sess import -p /path/to/project backup.tar.gz
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x claude session fz](#x-claude-session-fz) | FZF アプリを起動してローカルセッション対話的に閲覧・管理する |
| [x claude session ls](#x-claude-session-ls) | ローカルに保存されたセッションを一覧表示する |
| [x claude session rm](#x-claude-session-rm) | 指定したローカルセッションを削除する |
| [x claude session cat](#x-claude-session-cat) | 指定したセッションの会話データを出力する |
| [x claude session preview](#x-claude-session-preview) | セッションを簡潔で読みやすい形式でプレビューする |
| [x claude session extract](#x-claude-session-extract) | セッション内容を構造化されたディレクトリに抽出する |
| [x claude session export](#x-claude-session-export) | プロジェクトのセッションデータをバックアップファイルにエクスポートする |
| [x claude session import](#x-claude-session-import) | バックアップファイルからセッションデータをプロジェクトにインポートする |


### x claude session fz

FZF アプリを起動してローカルセッション対話的に閲覧・管理する


- **使用方法**:

```sh
x claude session|sess fz
```

### x claude session ls

ローカルに保存されたセッションを一覧表示する


- **使用方法**:

```sh
x claude session|sess ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--all`, `-a` | すべてのプロジェクトのセッションを一覧表示する |
| `--project`, `-p` | 現在のプロジェクトのセッションのみ一覧表示する |
| `--csv`, `-c` | 結果を CSV 形式で出力する |
| `--tsv`, `-t` | 結果を TSV 形式で出力する |
| `--json`, `-j` | 結果を JSON 形式で出力する |


### x claude session rm

指定したローカルセッションを削除する


- **使用方法**:

```sh
x claude session|sess rm [FLAGS] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | セッション ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--forced`, `-f` | 確認なしで強制削除する |
| `--dry-run` | 何も削除せずに、何が削除されるかを表示する |


### x claude session cat

指定したセッションの会話データを出力する


- **使用方法**:

```sh
x claude session|sess cat [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | セッション ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--full` | 会話全体を出力する |
| `--part` | 最初と最後のやり取りのみを出力する |
| `--csv`, `-c` | 結果を CSV 形式で出力する |
| `--tsv`, `-t` | 結果を TSV 形式で出力する |
| `--json`, `-j` | 結果を JSON 形式で出力する |


### x claude session preview

セッションを簡潔で読みやすい形式でプレビューする


- **使用方法**:

```sh
x claude session|sess preview [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | セッション ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--full` | 会話全体のプレビューを表示する |
| `--part` | 最初と最後のやり取りのみを表示する |


### x claude session extract

セッション内容を構造化されたディレクトリに抽出する


- **使用方法**:

```sh
x claude session|sess extract [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--session` |  | セッション ID を指定する |
| `--output` |  | 出力先ディレクトリのパスを指定する (省略可) |


### x claude session export

プロジェクトのセッションデータをバックアップファイルにエクスポートする


- **使用方法**:

```sh
x claude session|sess export [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-p`, `--project` |  | エクスポートするプロジェクトのパスを指定する |
| `-o`, `--output` |  | 出力ファイルパスを指定する。hub にアップロードする場合は "-" を使う |


### x claude session import

バックアップファイルからセッションデータをプロジェクトにインポートする


- **使用方法**:

```sh
x claude session|sess import [OPTIONS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | バックアップファイルのパス |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-p`, `--project` |  | インポート先のプロジェクトパスを指定する |
| `-i`, `--input` |  | 入力するバックアップファイルのパスを指定する |
