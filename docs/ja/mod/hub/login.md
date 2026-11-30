---
url: /ja/mod/hub/login.md
---
# x hub login

ログイン／アカウント登録


::: tip AIエージェントのログインフロー：
1. `x hub login` を実行する
2. 出力から URL=xxx を読み取る
3. URL をユーザーに送り、ブラウザで開いて認可を完了するよう依頼する（ユーザーが完了を返信する必要はなく、プログラムが自動的にポーリングする）
4. 出力に STATUS=success が現れるまで待つ。これがログイン成功を意味する

ポーリングがタイムアウトまたは中断された場合は（STATUS=timeout）、ユーザーが認可を完了した後に

`x hub login verify` を実行して再確認する：STATUS=success はログイン成功、

STATUS=pending はブラウザでの認可がまだ完了していないことを示す。
:::


## 使用例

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

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | WeChat QRコードでのログイン |
| [x hub login wechat](#x-hub-login-wechat) | ウェブページ経由のWeChatログイン |
| [x hub login github](#x-hub-login-github) | ウェブページ経由のGitHubログイン |
| [x hub login email](#x-hub-login-email) | メールアドレスでのログイン（事前にメールアドレスの紐付けが必要） |
| [x hub login verify](#x-hub-login-verify) | ログインが完了したかを手動で確認する（自動ポーリング終了後に使用） |


### x hub login wxqr

WeChat QRコードでのログイン


- **使用方法**:

```sh
x hub login wxqr
```

### x hub login wechat

ウェブページ経由のWeChatログイン


- **使用方法**:

```sh
x hub login wechat
```

### x hub login github

ウェブページ経由のGitHubログイン


- **使用方法**:

```sh
x hub login github
```

### x hub login email

メールアドレスでのログイン（事前にメールアドレスの紐付けが必要）


- **使用方法**:

```sh
x hub login email
```

### x hub login verify

ログインが完了したかを手動で確認する（自動ポーリング終了後に使用）


- **使用方法**:

```sh
x hub login verify <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ログイン用チケット（省略時は前回のポーリングのチケットを使用） |
