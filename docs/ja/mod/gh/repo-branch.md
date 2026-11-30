---
url: /ja/mod/gh/repo-branch.md
---
# x gh repo branch

リポジトリのブランチ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | 対話型 UI でリポジトリのブランチを表示 |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | リポジトリのブランチ一覧を表示する |
| [x gh repo branch info](#x-gh-repo-branch-info) | ブランチの詳細情報を表示する |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | ブランチの参照情報を表示する |
| [x gh repo branch create](#x-gh-repo-branch-create) | リポジトリにブランチを作成する |
| [x gh repo branch default](#x-gh-repo-branch-default) | リポジトリのデフォルトブランチを設定する |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | リポジトリのブランチの名前を変更する |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | リポジトリからブランチを削除する |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | リポジトリの保護ブランチ管理 |


### x gh repo branch ls

対話型 UI でリポジトリのブランチを表示


- **使用例**:

対話型 UI を使って x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示する

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

対話型 UI を使って x-cmd/x-cmd リポジトリのすべての保護ブランチを一覧表示する

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

リポジトリのブランチ一覧を表示する


- **使用例**:

ターミナルテーブルで x-cmd/x-cmd リポジトリのすべてのブランチを表示する

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

ターミナルテーブルで x-cmd/x-cmd リポジトリのすべての保護ブランチを表示する

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh repo branch ll
```

### x gh repo branch info

ブランチの詳細情報を表示する


- **使用例**:

x-cmd/x-cmd リポジトリの main ブランチの詳細を表示する

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **使用方法**:

```sh
x gh repo branch info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch ref

ブランチの参照情報を表示する


- **使用例**:

x-cmd/x-cmd の main ブランチの参照情報を表示する

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **使用方法**:

```sh
x gh repo branch ref <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch create

リポジトリにブランチを作成する


- **使用方法**:

```sh
x gh repo branch create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch default

リポジトリのデフォルトブランチを設定する


- **使用方法**:

```sh
x gh repo branch default <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch rename

リポジトリのブランチの名前を変更する


- **使用方法**:

```sh
x gh repo branch rename <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 新しいブランチ名 |


### x gh repo branch rm

リポジトリからブランチを削除する


- **使用方法**:

```sh
x gh repo branch rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch protection

リポジトリの保護ブランチ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | 保護ブランチの一覧 |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | 保護ブランチの情報 |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | リポジトリの保護ブランチを設定する |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | リポジトリの保護ブランチ戦略を削除する |


### x gh repo branch protection ls

保護ブランチの一覧


- **使用方法**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

保護ブランチの情報


- **使用方法**:

```sh
x gh repo branch protection info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch protection set

リポジトリの保護ブランチを設定する


- **使用方法**:

```sh
x gh repo branch protection set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x gh repo branch protection unset

リポジトリの保護ブランチ戦略を削除する


- **使用方法**:

```sh
x gh repo branch protection unset <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |
