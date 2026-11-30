---
url: /ja/mod/cb/avatar.md
---
# x cb avatar

ユーザーアドレスブック管理

## 使用例

ユーザー &lt;user_path&gt; を現在のセッションのアドレスブックに追加する

```sh
x cb avatar add <key> <user_path>
```

&lt;key&gt; を使用して、アドレスブックに &lt;user_path&gt; として保存されているユーザーをリポジトリの共同作業者に追加する

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | 現在のセッション記録のすべてのアドレスブックを一覧表示する |
| [x cb avatar add](#x-cb-avatar-add) | アドレスブックにキーと値を追加または編集する |
| [x cb avatar get](#x-cb-avatar-get) | キーからアドレスブックレコードの値を取得する |


### x cb avatar ls

現在のセッション記録のすべてのアドレスブックを一覧表示する


- **使用方法**:

```sh
x cb avatar ls
```

### x cb avatar add

アドレスブックにキーと値を追加または編集する


- **使用方法**:

```sh
x cb avatar add|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレスブックのキー |
| `#2` | アドレスブックの値 |


### x cb avatar get

キーからアドレスブックレコードの値を取得する


- **使用方法**:

```sh
x cb avatar get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレスブックのキー |
