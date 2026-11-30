---
url: /ja/mod/gh/wf.md
---
# x gh wf

`x gh action workflow` の短縮エイリアス

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh wf ls](#x-gh-wf-ls) | ワークフロー情報を対話的に表示する |
| [x gh wf ll](#x-gh-wf-ll) | リポジトリのワークフローを一覧表示する |
| [x gh wf view](#x-gh-wf-view) | ワークフローの実行概要を一覧表示する |
| [x gh wf run](#x-gh-wf-run) | workflow_dispatch イベントを作成してワークフローを実行する |
| [x gh wf disable](#x-gh-wf-disable) | ワークフローを無効化する |
| [x gh wf enable](#x-gh-wf-enable) | ワークフローを有効化する |


### x gh wf ls

ワークフロー情報を対話的に表示する


- **使用方法**:

```sh
x gh wf ls
```

### x gh wf ll

リポジトリのワークフローを一覧表示する


- **使用方法**:

```sh
x gh wf ll
```

### x gh wf view

ワークフローの実行概要を一覧表示する


- **使用方法**:

```sh
x gh wf view|v <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー ID (`x gh action workflow ls` で取得) |


### x gh wf run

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
x gh wf run|dispatch <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー &lt;name&gt; または &lt;relative_file_path&gt; または .id=&lt;workflow_id&gt; |


### x gh wf disable

ワークフローを無効化する


- **使用方法**:

```sh
x gh wf disable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー ID (`x gh action workflow ls` で取得) |


### x gh wf enable

ワークフローを有効化する


- **使用方法**:

```sh
x gh wf enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ワークフロー ID (`x gh action workflow ls` で取得) |
