---
url: /ja/mod/gh/notification.md
---
# x gh notification

通知管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh notification ls](#x-gh-notification-ls) | 対話型 UI ですべての通知を一覧表示する |
| [x gh notification ll](#x-gh-notification-ll) | ターミナルテーブルで通知を一覧表示する |
| [x gh notification info](#x-gh-notification-info) | 通知の詳細情報を表示する |
| [x gh notification mark](#x-gh-notification-mark) | 通知を既読としてマークする |


### x gh notification ls

対話型 UI ですべての通知を一覧表示する


- **使用方法**:

```sh
x gh notification|n ls
```

### x gh notification ll

ターミナルテーブルで通知を一覧表示する


- **使用方法**:

```sh
x gh notification|n ll
```

### x gh notification info

通知の詳細情報を表示する


- **使用方法**:

```sh
x gh notification|n info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |


### x gh notification mark

通知を既読としてマークする


- **使用方法**:

```sh
x gh notification|n mark <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知 ID |
