---
url: /ja/mod/hub/login.md
---
# x hub login

ログイン／アカウント登録


::: tip
非ブロッキングログイン：出力された URL をユーザーに送って承認してもらいます。TOKEN とローカル設定は既に完了しており、承認後（最大60秒）で API と x hub サブコマンドがそのまま使えます。それまでは 401 token_not_active の場合に再試行してください。
:::


## 使用例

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

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | ブラウザを開いてログインと承認を行う |
| [x hub login wxqr](#x-hub-login-wxqr) | ターミナル内の WeChat QR コード、スキャンしてログイン |
| [x hub login email](#x-hub-login-email) | メール認証ログイン（紐付け済みのメールが必要） |
| [x hub login agent](#x-hub-login-agent) | 非ブロッキング：URL と TOKEN を出力した後、設定を保存して即座に終了します。出力された HINT に従ってください |


### x hub login website

ブラウザを開いてログインと承認を行う


- **使用方法**:

```sh
x hub login website
```

### x hub login wxqr

ターミナル内の WeChat QR コード、スキャンしてログイン


- **使用方法**:

```sh
x hub login wxqr
```

### x hub login email

メール認証ログイン（紐付け済みのメールが必要）


- **使用方法**:

```sh
x hub login email
```

### x hub login agent

非ブロッキング：URL と TOKEN を出力した後、設定を保存して即座に終了します。出力された HINT に従ってください


- **使用方法**:

```sh
x hub login agent
```