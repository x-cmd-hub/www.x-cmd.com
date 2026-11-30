---
url: /ja/mod/fjo/user.md
---
# x fjo user

ユーザー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | ユーザー情報を表示する |
| [x fjo user repo](#x-fjo-user-repo) | ユーザーリポジトリの管理 |
| [x fjo user email](#x-fjo-user-email) | 現在のユーザーのメールアドレスを一覧表示する |


### x fjo user info

ユーザー情報を表示する


- **使用例**:

現在のユーザー情報を表示する

```sh
x fjo user info
```

&lt;username&gt; のユーザー情報を表示する

```sh
x fjo user info <username>
```

- **使用方法**:

```sh
x fjo user info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログイン |


### x fjo user repo

ユーザーリポジトリの管理


- **使用例**:

対話型 UI で現在のユーザーのリポジトリを一覧表示する

```sh
x fjo user repo ls
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | 対話型 UI でユーザーのリポジトリを表示する |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | ユーザーのリポジトリを一覧表示する |
| [x fjo user repo create](#x-fjo-user-repo-create) | 現在のユーザー向けにリポジトリを作成する |


### x fjo user repo ls

対話型 UI でユーザーのリポジトリを表示する


- **使用方法**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

ユーザーのリポジトリを一覧表示する


- **使用方法**:

```sh
x fjo user repo ll
```

### x fjo user repo create

現在のユーザー向けにリポジトリを作成する


- **使用方法**:

```sh
x fjo user repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x fjo user email

現在のユーザーのメールアドレスを一覧表示する


- **使用方法**:

```sh
x fjo user email
```