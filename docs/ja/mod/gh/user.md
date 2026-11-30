---
url: /ja/mod/gh/user.md
---
# x gh user

ユーザー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | ユーザー情報を表示する |
| [x gh user email](#x-gh-user-email) | 現在のユーザーのメールアドレスを一覧表示する |
| [x gh user issue](#x-gh-user-issue) | ユーザーの Issue を一覧表示する |
| [x gh user repo](#x-gh-user-repo) | ユーザーリポジトリの管理 |
| [x gh user ssh](#x-gh-user-ssh) | ユーザーの公開 SSH キーの管理 |
| [x gh user gpg](#x-gh-user-gpg) | ユーザーの GPG キーの管理 |


### x gh user info

ユーザー情報を表示する


- **使用例**:

現在のユーザー情報を表示する

```sh
x gh user info
```

&lt;username&gt; のユーザー情報を表示する

```sh
x gh user info <username>
```

- **使用方法**:

```sh
x gh user info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログイン名 |


### x gh user email

現在のユーザーのメールアドレスを一覧表示する


- **使用方法**:

```sh
x gh user email
```

### x gh user issue

ユーザーの Issue を一覧表示する


- **使用方法**:

```sh
x gh user issue
```

### x gh user repo

ユーザーリポジトリの管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | 対話型 UI でユーザーのリポジトリを表示する |
| [x gh user repo ll](#x-gh-user-repo-ll) | ユーザーのリポジトリを一覧表示する |
| [x gh user repo create](#x-gh-user-repo-create) | 現在のリポジトリを作成する |


### x gh user repo ls

対話型 UI でユーザーのリポジトリを表示する


- **使用方法**:

```sh
x gh user repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログイン名 |


### x gh user repo ll

ユーザーのリポジトリを一覧表示する


- **使用例**:

現在のユーザーのリポジトリを一覧表示する

```sh
x gh user repo ls
```

ユーザー &lt;username&gt; のリポジトリを一覧表示する

```sh
x gh user repo ls <username>
```

- **使用方法**:

```sh
x gh user repo ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログイン名 |


### x gh user repo create

現在のリポジトリを作成する


- **使用方法**:

```sh
x gh user repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x gh user ssh

ユーザーの公開 SSH キーの管理


- **使用例**:

現在のユーザーの公開 SSH キーを一覧表示する

```sh
x gh user ssh ls
```

stdin で公開鍵を渡して公開 SSH キーを作成する

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | ユーザーの公開 SSH キーを一覧表示する |
| [x gh user ssh create](#x-gh-user-ssh-create) | ユーザーの公開 SSH キーを作成する |
| [x gh user ssh info](#x-gh-user-ssh-info) | 公開 SSH キーの情報を出力する |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | ユーザーの公開 SSH キーを削除する |


### x gh user ssh ls

ユーザーの公開 SSH キーを一覧表示する


- **使用方法**:

```sh
x gh user ssh ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名を指定します。デフォルトは現在のユーザーです。 |


### x gh user ssh create

ユーザーの公開 SSH キーを作成する


- **使用例**:

公開 SSH キーを作成し、キーのタイトルを &lt;title&gt; にする

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

stdin で公開鍵を渡して公開 SSH キーを作成する

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **使用方法**:

```sh
x gh user ssh create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開 SSH キー、stdin '-' |


### x gh user ssh info

公開 SSH キーの情報を出力する


- **使用方法**:

```sh
x gh user ssh info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開 SSH キーの ID (`x gh user ssh ls` で取得) |


### x gh user ssh rm

ユーザーの公開 SSH キーを削除する


- **使用方法**:

```sh
x gh user ssh rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開 SSH キーの ID (`x gh user ssh ls` で取得) |


### x gh user gpg

ユーザーの GPG キーの管理


- **使用例**:

現在のユーザーの GPG キーを一覧表示する

```sh
x gh user gpg ls
```

stdin パイプラインで現在のユーザーに GPG キーを追加する

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | ユーザーの GPG キーを一覧表示する |
| [x gh user gpg create](#x-gh-user-gpg-create) | ユーザーの GPG キーを作成する |
| [x gh user gpg info](#x-gh-user-gpg-info) | GPG キーの情報を出力する |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | ユーザーの GPG キーを削除する |


### x gh user gpg ls

ユーザーの GPG キーを一覧表示する


- **使用方法**:

```sh
x gh user gpg ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名を指定します。デフォルトは現在のユーザーです。 |


### x gh user gpg create

ユーザーの GPG キーを作成する



::: tip * 新しい GPG キーの生成について:
https://docs.github.com/ja/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* ASCII-armored 形式です。例: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **使用例**:

現在のユーザーに GPG キーを追加する

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

stdin パイプラインで現在のユーザーに GPG キーを追加する

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **使用方法**:

```sh
x gh user gpg create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ASCII-armored 形式の GPG キー。stdin(-) |


### x gh user gpg info

GPG キーの情報を出力する


- **使用方法**:

```sh
x gh user gpg info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | GPG キーの ID (`x gh user gpg ls` で取得) |


### x gh user gpg rm

ユーザーの GPG キーを削除する


- **使用方法**:

```sh
x gh user gpg rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | GPG キーの ID (`x gh user gpg ls` で取得) |
