---
url: /ja/mod/hub/access.md
---
# x hub access

アクセス制御 — ファイルを公開にするか、特定のユーザーにアクセス権を与える

## 使用例

クラウドファイルを公開アクセス可能にする

```sh
x hub access set --public <path>
```

ユーザーにクラウドファイルへのアクセス権を付与する

```sh
x hub access set --user <username> <path>
```

複数ユーザー（カンマ区切り）にクラウドファイルへのアクセス権��付与する

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

ファイルへの所有者以外のすべてのアクセスを取り除く

```sh
x hub access unset <path>
```

特定のユーザーのアクセス権を取り消す

```sh
x hub access unset --user <username> <path>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | ファイルのアクセス権限を設定する（公開または特定のユーザー） |
| [x hub access unset](#x-hub-access-unset) | アクセス権限を取り消す; --user なしの場合は所有者以外をすべて、--user ありの場合は指定したユーザーを削除します |


### x hub access set

ファイルのアクセス権限を設定する（公開または特定のユーザー）


- **使用方法**:

```sh
x hub access set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | クラウドファイルのパス |


### x hub access unset

アクセス権限を取り消す; --user なしの場合は所有者以外をすべて、--user ありの場合は指定したユーザーを削除します


- **使用方法**:

```sh
x hub access unset <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` |  |
