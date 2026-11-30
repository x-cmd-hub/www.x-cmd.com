---
url: /ja/mod/tea/user.md
---
# x tea user

ユーザー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | ユーザー情報を表示する |
| [x tea user repo](#x-tea-user-repo) | ユーザーリポジトリの管理 |
| [x tea user email](#x-tea-user-email) | 現在のユーザーのメールアドレスを一覧表示する |


### x tea user info

ユーザー情報を表示する


- **使用例**:

現在のユーザー情報を表示する

```sh
x tea user info
```

&lt;username&gt; のユーザー情報を表示する

```sh
x tea user info <username>
```

- **使用方法**:

```sh
x tea user info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログイン |


### x tea user repo

ユーザーリポジトリの管理


- **使用例**:

対話型 UI で現在のユーザーのリポジトリを一覧表示する

```sh
x tea user repo ls
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | 対話型 UI でユーザーのリポジトリを表示する |
| [x tea user repo ll](#x-tea-user-repo-ll) | ユーザーのリポジトリを一覧表示する |
| [x tea user repo create](#x-tea-user-repo-create) | 現在のユーザーのリポジトリを作成する |


### x tea user repo ls

対話型 UI でユーザーのリポジトリを表示する


- **使用方法**:

```sh
x tea user repo ls
```

### x tea user repo ll

ユーザーのリポジトリを一覧表示する


- **使用方法**:

```sh
x tea user repo ll
```

### x tea user repo create

現在のユーザーのリポジトリを作成する


- **使用方法**:

```sh
x tea user repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x tea user email

現在のユーザーのメールアドレスを一覧表示する


- **使用方法**:

```sh
x tea user email
```