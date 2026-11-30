---
url: /ja/mod/gt/avatar.md
---
# x gt avatar

ユーザーアドレス帳管理

## 使用例

ユーザー &lt;user_path&gt; を現在のセッションのアドレス帳に追加
アドレス帳 &lt;user_path&gt; に記録された &lt;key&gt; を使って、ユーザーをリポジトリの共同作業者として追加します


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | 現在のセッションのすべてのアドレス帳を一覧表示する |
| [x gt avatar add](#x-gt-avatar-add) | アドレス帳にキーと値を追加または編集する |
| [x gt avatar get](#x-gt-avatar-get) | キーからアドレス帳レコードの値を取得する |


### x gt avatar ls

現在のセッションのすべてのアドレス帳を一覧表示する


- **使用方法**:

```sh
x gt avatar ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--raw` | 出力形式を キー=値 にする |


### x gt avatar add

アドレス帳にキーと値を追加または編集する


- **使用方法**:

```sh
x gt avatar add|put <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレス帳のキー |
| `#2` | アドレス帳の値 |


### x gt avatar get

キーからアドレス帳レコードの値を取得する


- **使用方法**:

```sh
x gt avatar get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アドレス帳のキー |
