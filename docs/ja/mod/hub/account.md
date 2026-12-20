---
url: /ja/mod/hub/account.md
---
# x hub account

アカウント管理 — 情報表示、名前変更、紐付け、プランのアップグレード

## 使用例

アカウント情報を表示（名前、地域、メール、プラン、ストレージ使用量）

```sh
x hub account info
```

アカウントにログイン/登録

```sh
x hub account login
```

メールでログイン

```sh
x hub account login email <email>
```

アカウント名を変更

```sh
x hub account rename <new_name>
```

メールアドレスを紐付ける

```sh
x hub account bind email <email>
```

アカウントのプランをアップグレード

```sh
x hub account upgrade --plan <plan>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | アカウントにログイン/登録。存在しない場合は自動登録 |
| [x hub account logout](#x-hub-account-logout) | アカウントからログアウトし、ローカルのトークンと鍵を消去 |
| [x hub account info](#x-hub-account-info) | アカウント情報（名前、地域、メール、プラン）とクラウドストレージ使用量を表示 |
| [x hub account rename](#x-hub-account-rename) | アカウント名を変更 |
| [x hub account upgrade](#x-hub-account-upgrade) | アカウントのプランをアップグレード（starter / pro、月額または年額） |
| [x hub account bind](#x-hub-account-bind) | メールアドレスを紐付けます。紐付け後はメールでのログインが可能になります |
| [x hub account delete](#x-hub-account-delete) | アカウントを削除（取り消せません） |


### x hub account login

アカウントにログイン/登録。存在しない場合は自動登録



::: tip
非ブロッキングログイン：出力された URL をユーザーに送って承認してもらいます。TOKEN とローカル設定は既に完了しており、承認後（最大60秒）で API と x hub サブコマンドがそのまま使えます。それまでは 401 token_not_active の場合に再試行してください。
:::


- **使用例**:

アカウントのログイン/登録（統一認証）、AIエージェントは直接実行できます

```sh
x hub login
```

ブラウザを開いてログインを承認（ブラウザ内で GitHub/WeChat/メールから選択可）

```sh
x hub login website
```

ターミナル内で WeChat の QR コードをスキャンして直接ログイン（本人認証、承認確認ページなし）

```sh
x hub login wxqr
```

メール認証で直接ログイン（本人認証、承認確認ページなし）

```sh
x hub login email <email>
```

非ブロッキングログイン：URL と TOKEN を出力し、設定を保存して即座に返ります

```sh
x hub login agent
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | ブラウザを開いてログインと承認を行う |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | ターミナル内の WeChat QR コード、スキャンしてログイン |
| [x hub account login email](#x-hub-account-login-email) | メール認証ログイン（紐付け済みのメールが必要） |
| [x hub account login agent](#x-hub-account-login-agent) | 非ブロッキング：URL と TOKEN を出力した後、設定を保存して即座に終了します。出力された HINT に従ってください |


### x hub account login website

ブラウザを開いてログインと承認を行う


- **使用方法**:

```sh
x hub account login website
```

### x hub account login wxqr

ターミナル内の WeChat QR コード、スキャンしてログイン


- **使用方法**:

```sh
x hub account login wxqr
```

### x hub account login email

メール認証ログイン（紐付け済みのメールが必要）


- **使用方法**:

```sh
x hub account login email
```

### x hub account login agent

非ブロッキング：URL と TOKEN を出力した後、設定を保存して即座に終了します。出力された HINT に従ってください


- **使用方法**:

```sh
x hub account login agent
```

### x hub account logout

アカウントからログアウトし、ローカルのトークンと鍵を消去


- **使用方法**:

```sh
x hub account logout
```

### x hub account info

アカウント情報（名前、地域、メール、プラン）とクラウドストレージ使用量を表示


- **使用方法**:

```sh
x hub account info
```

### x hub account rename

アカウント名を変更


- **使用方法**:

```sh
x hub account rename <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 新しいアカウント名 [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

アカウントのプランをアップグレード（starter / pro、月額または年額）


- **使用方法**:

```sh
x hub account upgrade
```

### x hub account bind

メールアドレスを紐付けます。紐付け後はメールでのログインが可能になります


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | メールアドレスを紐付ける |


### x hub account bind email

メールアドレスを紐付ける


- **使用方法**:

```sh
x hub account bind email <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | メールアドレス |


### x hub account delete

アカウントを削除（取り消せません）


- **使用方法**:

```sh
x hub account delete
```