---
url: /ja/mod/clawhub/account.md
---
# x clawhub account

アカウント管理（whoami/login/logout）

## 使用例

ログインしているかどうかを確認する

```sh
x clawhub is-login
```

現在ログイン中のアカウント情報を表示する

```sh
x clawhub account whoami
```

トークンでログインする

```sh
x clawhub account login clh_xxxx
```

ログアウトしてローカル token を削除する

```sh
x clawhub account logout
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | ログインしているかどうかを確認する (ログイン済みなら 0、それ以外なら 1 を返す) |
| [x clawhub account whoami](#x-clawhub-account-whoami) | 現在ログイン中のアカウント情報を表示する |
| [x clawhub account login](#x-clawhub-account-login) | ClawHub アカウントにログインする |
| [x clawhub account logout](#x-clawhub-account-logout) | アカウントからログアウトし、ローカル token を削除する |


### x clawhub account is-login

ログインしているかどうかを確認する (ログイン済みなら 0、それ以外なら 1 を返す)


- **使用方法**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

現在ログイン中のアカウント情報を表示する


- **使用方法**:

```sh
x clawhub account whoami
```

### x clawhub account login

ClawHub アカウントにログインする


- **使用例**:

Bearer トークンで ClawHub にログイン

```sh
x clawhub login clh_xxxx
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | Bearer トークンでログイン |


### x clawhub account login token

Bearer トークンでログイン


- **使用方法**:

```sh
x clawhub account login token <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ClawHub Bearer トークン（clh_ で始まる） |


### x clawhub account logout

アカウントからログアウトし、ローカル token を削除する


- **使用方法**:

```sh
x clawhub account logout
```