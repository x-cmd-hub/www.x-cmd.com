---
url: /ja/mod/mac/systemsetup.md
---
# x mac systemsetup

システム設定

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac systemsetup report](#x-mac-systemsetup-report) | 現在のタイムゾーン、起動ディスク、リモートアクセスの状態などを含むシステム設定レポートを表示する |
| [x mac systemsetup time](#x-mac-systemsetup-time) | システム時刻の取得または設定 |
| [x mac systemsetup date](#x-mac-systemsetup-date) | システム日付の取得または設定 |
| [x mac systemsetup timezone](#x-mac-systemsetup-timezone) | 現在のタイムゾーンの取得または設定 |
| [x mac systemsetup startupdisk](#x-mac-systemsetup-startupdisk) | 起動ディスクの取得または設定 |
| [x mac systemsetup attr](#x-mac-systemsetup-attr) | システム属性的照会または設定 |


### x mac systemsetup report

現在のタイムゾーン、起動ディスク、リモートアクセスの状態などを含むシステム設定レポートを表示する


- **使用方法**:

```sh
x mac systemsetup|ss report
```

### x mac systemsetup time

システム時刻の取得または設定


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac systemsetup time get](#x-mac-systemsetup-time-get) | システム時刻を取得する |
| [x mac systemsetup time set](#x-mac-systemsetup-time-set) | システム時刻を設定する |


### x mac systemsetup time get

システム時刻を取得する


- **使用方法**:

```sh
x mac systemsetup|ss time get
```

### x mac systemsetup time set

システム時刻を設定する


- **使用方法**:

```sh
x mac systemsetup|ss time set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 時刻 (hh:mm:ss) |


### x mac systemsetup date

システム日付の取得または設定


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac systemsetup date get](#x-mac-systemsetup-date-get) | システム日付を取得する |
| [x mac systemsetup date set](#x-mac-systemsetup-date-set) | システム日付を設定する |


### x mac systemsetup date get

システム日付を取得する


- **使用方法**:

```sh
x mac systemsetup|ss date get
```

### x mac systemsetup date set

システム日付を設定する


- **使用方法**:

```sh
x mac systemsetup|ss date set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 日付 (mm:dd:yy) |


### x mac systemsetup timezone

現在のタイムゾーンの取得または設定


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac systemsetup timezone ls](#x-mac-systemsetup-timezone-ls) | システムが対応するタイムゾーンを一覧表示する |
| [x mac systemsetup timezone get](#x-mac-systemsetup-timezone-get) | システムが使用するタイムゾーンを取得する |
| [x mac systemsetup timezone set](#x-mac-systemsetup-timezone-set) | システムが使用するタイムゾーンを設定する |


### x mac systemsetup timezone ls

システムが対応するタイムゾーンを一覧表示する


- **使用方法**:

```sh
x mac systemsetup|ss timezone|tz ls
```

### x mac systemsetup timezone get

システムが使用するタイムゾーンを取得する


- **使用方法**:

```sh
x mac systemsetup|ss timezone|tz get
```

### x mac systemsetup timezone set

システムが使用するタイムゾーンを設定する


- **使用方法**:

```sh
x mac systemsetup|ss timezone|tz set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タイムゾーン |


### x mac systemsetup startupdisk

起動ディスクの取得または設定


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac systemsetup startupdisk ls](#x-mac-systemsetup-startupdisk-ls) | 利用可能な起動ディスクをすべて一覧表示する |
| [x mac systemsetup startupdisk get](#x-mac-systemsetup-startupdisk-get) | システムが使用する起動ディスクのパスを取得する |
| [x mac systemsetup startupdisk set](#x-mac-systemsetup-startupdisk-set) | システムが使用する起動ディスクのパスを設定する |


### x mac systemsetup startupdisk ls

利用可能な起動ディスクをすべて一覧表示する


- **使用方法**:

```sh
x mac systemsetup|ss startupdisk|sdisk ls
```

### x mac systemsetup startupdisk get

システムが使用する起動ディスクのパスを取得する


- **使用方法**:

```sh
x mac systemsetup|ss startupdisk|sdisk get
```

### x mac systemsetup startupdisk set

システムが使用する起動ディスクのパスを設定する


- **使用方法**:

```sh
x mac systemsetup|ss startupdisk|sdisk set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 起動ディスクのパス |


### x mac systemsetup attr

システム属性的照会または設定


- **使用例**:

スリープモードに入る前のコンピューターのアイドル時間を取得する

```sh
x mac ss attr sleep
```

コンピューターがスリープモードに入る前のアイドル時間を 2 分に設定する

```sh
x mac ss attr sleep 2
```

- **使用方法**:

```sh
x mac systemsetup|ss attr <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | システムプロパティ<br>`networktime` &#124; `wakeon-net` &#124; `wakeon-modem` &#124; `restart-freeze` &#124; `restart-powerfailure` ... |
| `#2` | 属性値 |
