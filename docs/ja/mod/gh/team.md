---
url: /ja/mod/gh/team.md
---
# x gh team

チーム管理

## 使用例

現在のユーザーのチームを一覧表示する

```sh
x gh team ls
```

組織 &lt;org_path&gt; のチームを一覧表示する

```sh
x gh team ls --org <org_path>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | 現在のユーザーまたは組織のチームを一覧表示する |
| [x gh team info](#x-gh-team-info) | 名前でチーム情報を取得する |
| [x gh team create](#x-gh-team-create) | チームを作成する |
| [x gh team edit](#x-gh-team-edit) | チームを編集する |
| [x gh team rm](#x-gh-team-rm) | チームを削除する |
| [x gh team child](#x-gh-team-child) | 指定したチームの子チームを一覧表示する |
| [x gh team repo](#x-gh-team-repo) | 組織チームのリポジトリ管理 |


### x gh team ls

現在のユーザーまたは組織のチームを一覧表示する


- **使用例**:

現在のユーザーのチームを一覧表示する

```sh
x gh team ls
```

組織 &lt;org_path&gt; のチームを一覧表示する

```sh
x gh team ls --org <org_path>
```

- **使用方法**:

```sh
x gh team ls
```

### x gh team info

名前でチーム情報を取得する


- **使用方法**:

```sh
x gh team info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チームスラグ |


### x gh team create

チームを作成する


- **使用方法**:

```sh
x gh team create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チーム名 |


### x gh team edit

チームを編集する


- **使用方法**:

```sh
x gh team edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 編集するチームのスラグ |


### x gh team rm

チームを削除する


- **使用方法**:

```sh
x gh team rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チームスラグ |


### x gh team child

指定したチームの子チームを一覧表示する


- **使用方法**:

```sh
x gh team child <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チームスラグ |


### x gh team repo

組織チームのリポジトリ管理


- **使用例**:

認証済みユーザーに表示されるチームのリポジトリを一覧表示する

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

既存のリポジトリ &lt;repo_1&gt; &lt;repo_2&gt; をチームに追加する

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | 認証済みユーザーに表示されるチームのリポジトリを一覧表示する |
| [x gh team repo check](#x-gh-team-repo-check) | チームがリポジトリの権限を持っているか確認する |
| [x gh team repo add](#x-gh-team-repo-add) | 既存のリポジトリをチームに追加する |
| [x gh team repo edit](#x-gh-team-repo-edit) | リポジトリに対するチームの権限を更新する |
| [x gh team repo rm](#x-gh-team-repo-rm) | 組織チームからリポジトリを削除する |


### x gh team repo ls

認証済みユーザーに表示されるチームのリポジトリを一覧表示する


- **使用方法**:

```sh
x gh team repo ls
```

### x gh team repo check

チームがリポジトリの権限を持っているか確認する


- **使用方法**:

```sh
x gh team repo check <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 'リポジトリ名' |


### x gh team repo add

既存のリポジトリをチームに追加する


- **使用例**:

既存のリポジトリ &lt;repo_1&gt; &lt;repo_2&gt; をチームに追加する

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **使用方法**:

```sh
x gh team repo add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 'リポジトリ名' |


### x gh team repo edit

リポジトリに対するチームの権限を更新する


- **使用方法**:

```sh
x gh team repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 'リポジトリ名' |


### x gh team repo rm

組織チームからリポジトリを削除する


- **使用方法**:

```sh
x gh team repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 'リポジトリ名' |
