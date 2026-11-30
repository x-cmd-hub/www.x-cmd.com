---
url: /ja/mod/tea/avatar.md
---
# x tea avatar

ユーザーアドレス帳の管理

## 使用例

ユーザー &lt;user_path&gt; を現在のセッションのアドレス帳に追加する

```sh
x tea avatar add <key> <user_path>
```

アドレス帳 &lt;user_path&gt; に記録された &lt;key&gt; を使用して、そのユーザーをリポジトリの共同作業者として追加する

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | 現在のセッション記録のすべてのアドレスブックを一覧表示する |
| [x tea avatar add](#x-tea-avatar-add) | アドレスブックにキーと値を追加または編集する |
| [x tea avatar get](#x-tea-avatar-get) | キーからアドレスブックレコードの値を取得する |


### x tea avatar ls

現在のセッション記録のすべてのアドレスブックを一覧表示する


- **使用方法**:

```sh
x tea avatar ls
```

### x tea avatar add

アドレスブックにキーと値を追加または編集する


- **使用方法**:

```sh
x tea avatar add|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレスブックのキー |
| `#2` | アドレスブックの値 |


### x tea avatar get

キーからアドレスブックレコードの値を取得する


- **使用方法**:

```sh
x tea avatar get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレスブックのキー |
