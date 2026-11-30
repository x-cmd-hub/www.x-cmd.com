---
url: /ja/mod/gh/action-run.md
---
# x gh action run

実行管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh action run ls](#x-gh-action-run-ls) | 対話型UIでワークフロー実行情報を表示 |
| [x gh action run ll](#x-gh-action-run-ll) | リポジトリ内のワークフロー実行情報を一覧表示します |
| [x gh action run info](#x-gh-action-run-info) | ワークフロー実行情報を取得 |
| [x gh action run view](#x-gh-action-run-view) | ワークフロー実行のジョブ概要を一覧表示 |
| [x gh action run cancel](#x-gh-action-run-cancel) | ワークフロー実行をキャンセルします |
| [x gh action run rerun](#x-gh-action-run-rerun) | ワークフロー実行を再実行 |
| [x gh action run browse](#x-gh-action-run-browse) | ブラウザでワークフロー実行を開く |
| [x gh action run log](#x-gh-action-run-log) | ワークフロー実行のログを表示 |


### x gh action run ls

対話型UIでワークフロー実行情報を表示


- **使用例**:

x-cmd/xx リポジトリのワークフローを表示する対話型テーブル

```sh
x gh action run ls -r x-cmd/xx
```

- **使用方法**:

```sh
x gh action run ls
```

### x gh action run ll

リポジトリ内のワークフロー実行情報を一覧表示します


- **使用例**:

ターミナルテーブルで x-cmd/xx リポジトリのワークフローを表示

```sh
x gh action run ll -r x-cmd/xx
```

- **使用方法**:

```sh
x gh action run ll
```

### x gh action run info

ワークフロー実行情報を取得


- **使用例**:

x-cmd/xx リポジトリの実行 ID 9458657731 のワークフロー実行情報を表示

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **使用方法**:

```sh
x gh action run info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID (`x gh action run ls` で取得) |


### x gh action run view

ワークフロー実行のジョブ概要を一覧表示


- **使用例**:

x-cmd/xx リポジトリの ID 9458657731 のワークフロー実行のジョブ情報を表示

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **使用方法**:

```sh
x gh action run view|v <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID (`x gh action run ls` で取得) |


### x gh action run cancel

ワークフロー実行をキャンセルします


- **使用例**:

x-cmd/xx リポジトリの ID 9458657731 のワークフロー実行のジョブ情報をキャンセル

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **使用方法**:

```sh
x gh action run cancel <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID (`x gh action run ls` で取得) |


### x gh action run rerun

ワークフロー実行を再実行


- **使用例**:

x-cmd/xx リポジトリの ID 9458657731 のワークフロー実行のジョブ情報を再実行

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **使用方法**:

```sh
x gh action run rerun <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID (`x gh action run ls` で取得) |


### x gh action run browse

ブラウザでワークフロー実行を開く


- **使用例**:

Web ブラウザで `x-cmd/xx` リポジトリの ID `9458657731` のワークフロー実行のジョブ情報を開く。

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **使用方法**:

```sh
x gh action run browse|b <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID (`x gh action run ls` で取得) |


### x gh action run log

ワークフロー実行のログを表示


- **使用例**:

x-cmd/xx リポジトリの ID 9458657731 のワークフロー実行の実行ログを表示。

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **使用方法**:

```sh
x gh action run log <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行 ID (`x gh action run ls` で取得) |
