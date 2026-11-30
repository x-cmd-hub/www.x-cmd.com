---
url: /ja/mod/gl/user.md
---
# x gl user

ユーザー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | ユーザー情報を表示する |
| [x gl user email](#x-gl-user-email) | 現在のユーザーのメールアドレスを取得する |
| [x gl user ssh](#x-gl-user-ssh) | ユーザーの SSH キー管理 |
| [x gl user gpg](#x-gl-user-gpg) | ユーザーの GPG キー管理 |
| [x gl user repo](#x-gl-user-repo) | ユーザーのリポジトリ管理 |


### x gl user info

ユーザー情報を表示する


- **使用方法**:

```sh
x gl user info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; または .id=&lt;user_id&gt; (空の場合は現在のユーザー) |


### x gl user email

現在のユーザーのメールアドレスを取得する


- **使用方法**:

```sh
x gl user email
```

### x gl user ssh

ユーザーの SSH キー管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | ユーザーの公開 SSH キーを一覧表示する |
| [x gl user ssh info](#x-gl-user-ssh-info) | 公開 SSH キーの情報を出力する |
| [x gl user ssh create](#x-gl-user-ssh-create) | ユーザーの公開 SSH キーを作成する |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | ユーザーの公開 SSH キーを削除する |


### x gl user ssh ls

ユーザーの公開 SSH キーを一覧表示する


- **使用方法**:

```sh
x gl user ssh ls
```

### x gl user ssh info

公開 SSH キーの情報を出力する


- **使用方法**:

```sh
x gl user ssh info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | SSH キーの ID |


### x gl user ssh create

ユーザーの公開 SSH キーを作成する


- **使用方法**:

```sh
x gl user ssh create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開 SSH キー。stdin ("-") |


### x gl user ssh rm

ユーザーの公開 SSH キーを削除する


- **使用方法**:

```sh
x gl user ssh rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | SSH キーの ID |


### x gl user gpg

ユーザーの GPG キー管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | ユーザーの GPG キーを一覧表示する |
| [x gl user gpg info](#x-gl-user-gpg-info) | GPG キーの情報を出力する |
| [x gl user gpg create](#x-gl-user-gpg-create) | ユーザーの GPG キーを作成する |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | ユーザーの GPG キーを削除する |


### x gl user gpg ls

ユーザーの GPG キーを一覧表示する


- **使用方法**:

```sh
x gl user gpg ls
```

### x gl user gpg info

GPG キーの情報を出力する


- **使用方法**:

```sh
x gl user gpg info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | GPG キーの ID |


### x gl user gpg create

ユーザーの GPG キーを作成する


- **使用方法**:

```sh
x gl user gpg create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | GPG キー。stdin ("-") |


### x gl user gpg rm

ユーザーの GPG キーを削除する


- **使用方法**:

```sh
x gl user gpg rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | GPG キーの ID |


### x gl user repo

ユーザーのリポジトリ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | ユーザーのリポジトリを一覧表示する |


### x gl user repo ls

ユーザーのリポジトリを一覧表示する


- **使用方法**:

```sh
x gl user repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーパス (デフォルトは認証済みユーザー) |
