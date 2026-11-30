---
url: /ja/mod/tea/notification.md
---
# x tea notification

通知管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea notification ls](#x-tea-notification-ls) | インタラクティブ UI で通知を一覧表示する |
| [x tea notification ll](#x-tea-notification-ll) | ターミナルテーブルで通知を一覧表示する |
| [x tea notification info](#x-tea-notification-info) | 通知の詳細情報を表示する |
| [x tea notification mark](#x-tea-notification-mark) | 通知を既読にする |


### x tea notification ls

インタラクティブ UI で通知を一覧表示する


- **使用方法**:

```sh
x tea notification|n ls
```

### x tea notification ll

ターミナルテーブルで通知を一覧表示する


- **使用方法**:

```sh
x tea notification|n ll
```

### x tea notification info

通知の詳細情報を表示する


- **使用方法**:

```sh
x tea notification|n info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |


### x tea notification mark

通知を既読にする


- **使用方法**:

```sh
x tea notification|n mark <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |
