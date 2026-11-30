---
url: /ja/mod/cb/notification.md
---
# x cb notification

通知管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb notification ls](#x-cb-notification-ls) | 対話型 UI で通知を一覧表示する |
| [x cb notification ll](#x-cb-notification-ll) | ターミナルテーブルで通知を一覧表示する |
| [x cb notification info](#x-cb-notification-info) | 通知の詳細情報を表示する |
| [x cb notification mark](#x-cb-notification-mark) | 通知を既読にする |


### x cb notification ls

対話型 UI で通知を一覧表示する


- **使用方法**:

```sh
x cb notification|n ls
```

### x cb notification ll

ターミナルテーブルで通知を一覧表示する


- **使用方法**:

```sh
x cb notification|n ll
```

### x cb notification info

通知の詳細情報を表示する


- **使用方法**:

```sh
x cb notification|n info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |


### x cb notification mark

通知を既読にする


- **使用方法**:

```sh
x cb notification|n mark <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |
