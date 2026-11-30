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



::: tip AIエージェントのログインフロー：
1. `x hub login` を実行する
2. 出力から URL=xxx を読み取る
3. URL をユーザーに送り、ブラウザで開いて認可を完了するよう依頼する（ユーザーが完了を返信する必要はなく、プログラムが自動的にポーリングする）
4. 出力に STATUS=success が現れるまで待つ。これがログイン成功を意味する

ポーリングがタイムアウトまたは中断された場合は（STATUS=timeout）、ユーザーが認可を完了した後に

`x hub login verify` を実行して再確認する：STATUS=success はログイン成功、

STATUS=pending はブラウザでの認可がまだ完了していないことを示す。
:::


- **使用例**:

アカウントのログイン/登録、AIエージェントは直接実行できます

```sh
x hub login
```

GitHubでログインする

```sh
x hub login github
```

メールでログインする

```sh
x hub login email <email>
```

WeChatでログインし、有効期限を指定する（例：1d、7d）

```sh
x hub login --expire <duration> wechat
```

有効期限と地域を指定してメールでログインする

```sh
x hub login --expire <duration> --region <region> email <email>
```

ログインが完了したかを手動で確認する（自動ポーリング終了後に再確認）

```sh
x hub login verify
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | WeChat QRコードでのログイン |
| [x hub account login wechat](#x-hub-account-login-wechat) | ウェブページ経由のWeChatログイン |
| [x hub account login github](#x-hub-account-login-github) | ウェブページ経由のGitHubログイン |
| [x hub account login email](#x-hub-account-login-email) | メールアドレスでのログイン（事前にメールアドレスの紐付けが必要） |
| [x hub account login verify](#x-hub-account-login-verify) | ログインが完了したかを手動で確認する（自動ポーリング終了後に使用） |


### x hub account login wxqr

WeChat QRコードでのログイン


- **使用方法**:

```sh
x hub account login wxqr
```

### x hub account login wechat

ウェブページ経由のWeChatログイン


- **使用方法**:

```sh
x hub account login wechat
```

### x hub account login github

ウェブページ経由のGitHubログイン


- **使用方法**:

```sh
x hub account login github
```

### x hub account login email

メールアドレスでのログイン（事前にメールアドレスの紐付けが必要）


- **使用方法**:

```sh
x hub account login email
```

### x hub account login verify

ログインが完了したかを手動で確認する（自動ポーリング終了後に使用）


- **使用方法**:

```sh
x hub account login verify <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ログイン用チケット（省略時は前回のポーリングのチケットを使用） |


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