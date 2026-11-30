---
url: /ja/mod/shodan/notifier.md
---
# x shodan notifier

通知の管理

## 使用例

対話型ユーザーインターフェースで通知者を一覧表示

```sh
x shodan notifier ls
```

ターミナルユーザーインターフェースで通知者を一覧表示

```sh
x shodan notifier ll
```

デフォルトの通知者を検索

```sh
x shodan notifier info default
```

通知者を削除

```sh
x shodan notifier rm <notifier ID>
```

利用可能なすべての連絡方法を一覧表示

```sh
x shodan notifier provider
```

連絡先方法がメールで、説明が x-cmd、送信先メールアドレスが x-cmd@x-cmd.com の新しい通知者を追加

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | 対話型ユーザーインターフェースで通知者を一覧表示 |
| [x shodan notifier ll](#x-shodan-notifier-ll) | ターミナルユーザーインターフェースで通知者を一覧表示 |
| [x shodan notifier info](#x-shodan-notifier-info) | ID を基に管理情報を検索 |
| [x shodan notifier rm](#x-shodan-notifier-rm) | 通知者を削除 |
| [x shodan notifier create](#x-shodan-notifier-create) | 通知者を追加 |
| [x shodan notifier edit](#x-shodan-notifier-edit) | 通知者を編集 |
| [x shodan notifier provider](#x-shodan-notifier-provider) | 利用可能なすべての連絡方法を一覧表示 |


### x shodan notifier ls

対話型ユーザーインターフェースで通知者を一覧表示


- **使用方法**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

ターミナルユーザーインターフェースで通知者を一覧表示


- **使用方法**:

```sh
x shodan notifier ll
```

### x shodan notifier info

ID を基に管理情報を検索


- **使用方法**:

```sh
x shodan notifier info
```

### x shodan notifier rm

通知者を削除


- **使用方法**:

```sh
x shodan notifier rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 通知者 ID |


### x shodan notifier create

通知者を追加


- **使用方法**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | 通知方式 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-d`, `--description` | 描述 |
| `--` | 連絡先アドレス |


### x shodan notifier edit

通知者を編集


- **使用方法**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

利用可能なすべての連絡方法を一覧表示


- **使用方法**:

```sh
x shodan notifier provider
```