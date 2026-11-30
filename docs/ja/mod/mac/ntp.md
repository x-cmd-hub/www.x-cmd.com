---
url: /ja/mod/mac/ntp.md
---
# x mac ntp

ネットワークタイムプロトコル (NTP) の設定を管理

## 使用例

現在の NTP 状態を表示

```sh
x mac ntp status
```

ネットワーク時刻同期を有効にして、システムが時刻を自動同期するようにする

```sh
x mac ntp enable
```

NTP サーバーを time.asia.apple.com に設定

```sh
x mac ntp set time.asia.apple.com
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac ntp status](#x-mac-ntp-status) | 現在の NTP 状態（有効かどうかと設定されたタイムサーバー）を表示 |
| [x mac ntp enable](#x-mac-ntp-enable) | ネットワーク時刻同期を有効にして、システムが時刻を自動同期するようにする |
| [x mac ntp disable](#x-mac-ntp-disable) | ネットワーク時刻同期を無効にして、自動時刻更新を停止 |
| [x mac ntp set](#x-mac-ntp-set) | NTP サーバーアドレスを設定 |


### x mac ntp status

現在の NTP 状態（有効かどうかと設定されたタイムサーバー）を表示


- **使用方法**:

```sh
x mac ntp status
```

### x mac ntp enable

ネットワーク時刻同期を有効にして、システムが時刻を自動同期するようにする


- **使用方法**:

```sh
x mac ntp enable
```

### x mac ntp disable

ネットワーク時刻同期を無効にして、自動時刻更新を停止


- **使用方法**:

```sh
x mac ntp disable
```

### x mac ntp set

NTP サーバーアドレスを設定


- **使用方法**:

```sh
x mac ntp set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | NTP サーバーアドレス |
