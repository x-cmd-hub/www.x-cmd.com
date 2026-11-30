---
url: /ja/mod/gt/notification.md
---
# x gt notification

通知管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt notification ls](#x-gt-notification-ls) | 対話型 UI ですべての通知を一覧表示 |
| [x gt notification ll](#x-gt-notification-ll) | ターミナルテーブルですべての通知を一覧表示 |
| [x gt notification info](#x-gt-notification-info) | 通知の詳細情報を表示 |
| [x gt notification mark](#x-gt-notification-mark) | 通知を既読としてマーク |


### x gt notification ls

対話型 UI ですべての通知を一覧表示


- **使用方法**:

```sh
x gt notification|n ls
```

### x gt notification ll

ターミナルテーブルですべての通知を一覧表示


- **使用方法**:

```sh
x gt notification|n ll
```

### x gt notification info

通知の詳細情報を表示


- **使用方法**:

```sh
x gt notification|n info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |


### x gt notification mark

通知を既読としてマーク


- **使用方法**:

```sh
x gt notification|n mark <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |
