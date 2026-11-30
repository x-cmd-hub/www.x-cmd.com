---
url: /ja/mod/gh/action-artifact.md
---
# x gh action artifact

アーティファクト管理

## 使用例

リポジトリの成果物を一覧表示する

```sh
x gh action artifact ls --repo <owner/repo>
```

&lt;owner/repo&gt; リポジトリの成果物から &lt;artifact_id&gt; 成果物をローカルのデフォルトパスにダウンロードする

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

&lt;owner/repo&gt; リポジトリの成果物から &lt;artifact_id&gt; 成果物をローカルの現在のパスにダウンロードする

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | 所有者を指定してアーティファクトを対話的に表示 |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | リポジトリのアーティファクトを一覧表示する |
| [x gh action artifact info](#x-gh-action-artifact-info) | ワークフロー実行のアーティファクトの詳細情報を取得する |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | リポジトリのアーティファクトを削除する |
| [x gh action artifact download](#x-gh-action-artifact-download) | リポジトリのアーティファクトからアーティファクトをダウンロードする |


### x gh action artifact ls

所有者を指定してアーティファクトを対話的に表示


- **使用例**:

ワークフロー情報を表示する対話型テーブル

```sh
x gh action artifact ls -r x-cmd/xx
```

- **使用方法**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

リポジトリのアーティファクトを一覧表示する


- **使用例**:

ワークフロー情報を表示するターミナルテーブル

```sh
x gh action artifact ll -r x-cmd/xx
```

- **使用方法**:

```sh
x gh action artifact ll
```

### x gh action artifact info

ワークフロー実行のアーティファクトの詳細情報を取得する


- **使用例**:

x-cmd/xx リポジトリのワークフロー ID 1587823767 のビルドアーティファクトの詳細を取得する

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **使用方法**:

```sh
x gh action artifact info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アーティファクト ID (`x gh action artifact ls` で取得) |


### x gh action artifact rm

リポジトリのアーティファクトを削除する


- **使用例**:

x-cmd/xx リポジトリのワークフロー ID 1587823767 のビルドアーティファクトを削除する

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **使用方法**:

```sh
x gh action artifact rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アーティファクト ID (`x gh action artifact ls` で取得) |


### x gh action artifact download

リポジトリのアーティファクトからアーティファクトをダウンロードする


- **使用例**:

x-cmd/xx リポジトリからワークフロー実行 1587823767 のビルドアーティファクトをダウンロードする

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

`x-cmd/xx` リポジトリのワークフロー ID 1587823767 のビルドアーティファクトを現在のディレクトリにダウンロードする

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **使用方法**:

```sh
x gh action artifact download|install <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アーティファクト ID (`x gh action artifact ls` で取得) |
