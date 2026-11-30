---
url: /ja/mod/cb/user.md
---
# x cb user

ユーザー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | ユーザー情報を表示する |
| [x cb user repo](#x-cb-user-repo) | ユーザーリポジトリの管理 |
| [x cb user email](#x-cb-user-email) | 現在のユーザーのメールアドレスを一覧表示する |


### x cb user info

ユーザー情報を表示する


- **使用例**:

現在のユーザー情報を表示する

```sh
x cb user info
```

&lt;username&gt; のユーザー情報を表示する

```sh
x cb user info <username>
```

- **使用方法**:

```sh
x cb user info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログイン |


### x cb user repo

ユーザーリポジトリの管理


- **使用例**:

対話型 UI を使って現在のユーザーのリポジトリを一覧表示する

```sh
x cb user repo ls
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | 対話型 UI でユーザーのリポジトリを表示する |
| [x cb user repo ll](#x-cb-user-repo-ll) | ユーザーのリポジトリを一覧表示する |
| [x cb user repo create](#x-cb-user-repo-create) | 現在のユーザー向けにリポジトリを作成する |


### x cb user repo ls

対話型 UI でユーザーのリポジトリを表示する


- **使用方法**:

```sh
x cb user repo ls
```

### x cb user repo ll

ユーザーのリポジトリを一覧表示する


- **使用方法**:

```sh
x cb user repo ll
```

### x cb user repo create

現在のユーザー向けにリポジトリを作成する


- **使用方法**:

```sh
x cb user repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x cb user email

現在のユーザーのメールアドレスを一覧表示する


- **使用方法**:

```sh
x cb user email
```