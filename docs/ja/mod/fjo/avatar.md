---
url: /ja/mod/fjo/avatar.md
---
# x fjo avatar

ユーザーアドレス帳管理

## 使用例

ユーザー &lt;user_path&gt; を現在のセッションのアドレス帳に追加

```sh
x fjo avatar add <key> <user_path>
```

アドレス帳 &lt;user_path&gt; に記録された &lt;key&gt; を使用して、ユーザーをリポジトリの共同作業者として追加します

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | 現在のセッション記録のすべてのアドレスブックを一覧表示する |
| [x fjo avatar add](#x-fjo-avatar-add) | アドレスブックにキーと値を追加または編集する |
| [x fjo avatar get](#x-fjo-avatar-get) | キーからアドレスブックレコードの値を取得する |


### x fjo avatar ls

現在のセッション記録のすべてのアドレスブックを一覧表示する


- **使用方法**:

```sh
x fjo avatar ls
```

### x fjo avatar add

アドレスブックにキーと値を追加または編集する


- **使用方法**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレスブックのキー |
| `#2` | アドレスブックの値 |


### x fjo avatar get

キーからアドレスブックレコードの値を取得する


- **使用方法**:

```sh
x fjo avatar get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレスブックのキー |
