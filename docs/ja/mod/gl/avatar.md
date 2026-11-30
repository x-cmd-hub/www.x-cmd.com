---
url: /ja/mod/gl/avatar.md
---
# x gl avatar

ユーザーアドレス帳管理

## 使用例

ユーザー &lt;user_id&gt; を現在のセッションのアドレス帳に追加する
アドレス帳 &lt;key&gt; に記録されたユーザー &lt;user_id&gt; を使ってリポジトリのメンバーとして追加する


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | 現在のセッション記録のすべてのアドレス帳を一覧表示する |
| [x gl avatar add](#x-gl-avatar-add) | アドレス帳にキーと値を追加または編集する |
| [x gl avatar get](#x-gl-avatar-get) | キーでアドレス帳レコードの値を取得する |


### x gl avatar ls

現在のセッション記録のすべてのアドレス帳を一覧表示する


- **使用方法**:

```sh
x gl avatar ls
```

### x gl avatar add

アドレス帳にキーと値を追加または編集する


- **使用方法**:

```sh
x gl avatar add|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレス帳のキー |
| `#2` | アドレス帳の値 |


### x gl avatar get

キーでアドレス帳レコードの値を取得する


- **使用方法**:

```sh
x gl avatar get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレス帳のキー |
