---
url: /ja/mod/gh/avatar.md
---
# x gh avatar

ユーザーアドレス帳管理

## 使用例

ユーザー &lt;user_path&gt; を現在のセッションのアドレス帳に追加する
アドレス帳 &lt;user_path&gt; に記録された &lt;key&gt; を使って、そのユーザーをリポジトリの共同作業者に追加する


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | 現在のセッションに登録されたすべてのアドレス帳を一覧表示する |
| [x gh avatar add](#x-gh-avatar-add) | アドレス帳にキーと値を追加または編集する |
| [x gh avatar get](#x-gh-avatar-get) | キーからアドレス帳レコードの値を取得する |


### x gh avatar ls

現在のセッションに登録されたすべてのアドレス帳を一覧表示する


- **使用方法**:

```sh
x gh avatar ls
```

### x gh avatar add

アドレス帳にキーと値を追加または編集する


- **使用方法**:

```sh
x gh avatar add|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレス帳のキー |
| `#2` | アドレス帳の値 |


### x gh avatar get

キーからアドレス帳レコードの値を取得する


- **使用方法**:

```sh
x gh avatar get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレス帳のキー |
