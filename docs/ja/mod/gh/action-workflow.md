---
url: /ja/mod/gh/action-workflow.md
---
# x gh action workflow

ワークフロー管理

## 使用例

リポジトリのワークフローを一覧表示する

```sh
x gh action workflow ls --repo <owner/repo>
```

ワークフローの実行概要を一覧表示する

```sh
x gh action workflow view --repo <owner/repo> <workflow_id>
```

workflow_dispatch イベントを作成してワークフローを実行する

```sh
x gh action workflow dispatch --repo <owner/repo> <workflow_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh action workflow ls](#x-gh-action-workflow-ls) | ワークフロー情報を対話的に表示する |
| [x gh action workflow ll](#x-gh-action-workflow-ll) | リポジトリのワークフローを一覧表示する |
| [x gh action workflow view](#x-gh-action-workflow-view) | ワークフローの実行概要を一覧表示する |
| [x gh action workflow run](#x-gh-action-workflow-run) | workflow_dispatch イベントを作成してワークフローを実行する |
| [x gh action workflow disable](#x-gh-action-workflow-disable) | ワークフローを無効化する |
| [x gh action workflow enable](#x-gh-action-workflow-enable) | ワークフローを有効化する |


### x gh action workflow ls

ワークフロー情報を対話的に表示する


- **使用方法**:

```sh
x gh action workflow ls
```

### x gh action workflow ll

リポジトリのワークフローを一覧表示する


- **使用方法**:

```sh
x gh action workflow ll
```

### x gh action workflow view

ワークフローの実行概要を一覧表示する


- **使用方法**:

```sh
x gh action workflow view|v <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー ID (`x gh action workflow ls` で取得) |


### x gh action workflow run

workflow_dispatch イベントを作成してワークフローを実行する


- **使用例**:

workflow_dispatch イベントを作成して &lt;workflow 名が Lint&gt; のワークフローを実行する

```sh
x gh action workflow run --repo <owner/repo> Lint
```

&lt;リモートファイル .github/workflows/lint.yml&gt; の workflow_dispatch イベントを実行し、キーと値のパラメータを渡す

```sh
x gh action workflow run --repo <owner/repo> -f name=x-cmd -f msg=hello lint.yml
x gh action workflow run --repo <owner/repo> --inputs '{"name":"x-cmd","msg":"hello"}' lint.yml

```

workflow_dispatch イベントを実行し、標準入力からキーと値のパラメータを渡す

```sh
echo '{"name":"x-cmd"}' | x gh action workflow run --repo <owner/repo> --inputs - .id=<workflow_id>
```

- **使用方法**:

```sh
x gh action workflow run|dispatch <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー &lt;name&gt; または &lt;relative_file_path&gt; または .id=&lt;workflow_id&gt; |


### x gh action workflow disable

ワークフローを無効化する


- **使用方法**:

```sh
x gh action workflow disable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー ID (`x gh action workflow ls` で取得) |


### x gh action workflow enable

ワークフローを有効化する


- **使用方法**:

```sh
x gh action workflow enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー ID (`x gh action workflow ls` で取得) |
