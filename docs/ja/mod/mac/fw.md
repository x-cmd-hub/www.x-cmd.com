---
url: /ja/mod/mac/fw.md
---
# x mac fw

ファイアウォールの管理

## 使用例

ファイアウォールの情報を表示

```sh
x mac fw info
```

ファイアウォールを有効化

```sh
x mac fw enable
```

Raycast アプリケーションをファイアウォールルールに追加

```sh
x mac fw app add /Applications/Raycast.app
```

「Stealth Mode」を有効にして、ホストが ping や一部のスキャンに応答しないようにする

```sh
x mac fw stealth enable
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | ファイアウォールの情報を表示 |
| [x mac fw enable](#x-mac-fw-enable) | ファイアウォールを有効化 |
| [x mac fw disable](#x-mac-fw-disable) | ファイアウォールを無効化 |
| [x mac fw blockall](#x-mac-fw-blockall) | ファイアウォールの「Block All Connections」モードを制御 |
| [x mac fw app](#x-mac-fw-app) | ファイアウォールルール内のアプリケーションを管理 |
| [x mac fw logging](#x-mac-fw-logging) | ファイアウォールのログ管理 |
| [x mac fw stealth](#x-mac-fw-stealth) | ファイアウォールの「Stealth Mode」を管理 |


### x mac fw info

ファイアウォールの情報を表示


- **使用方法**:

```sh
x mac fw info
```

### x mac fw enable

ファイアウォールを有効化


- **使用方法**:

```sh
x mac fw enable
```

### x mac fw disable

ファイアウォールを無効化


- **使用方法**:

```sh
x mac fw disable
```

### x mac fw blockall

ファイアウォールの「Block All Connections」モードを制御


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | 「Block All Incoming Connections」モードを有効にして、すべての着信接続を拒否 |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | 「Block All Incoming Connections」モードを無効にして、許可された接続を許可 |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | 「Block All Incoming Connections」モードの現在の状態を確認 |


### x mac fw blockall enable

「Block All Incoming Connections」モードを有効にして、すべての着信接続を拒否


- **使用方法**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

「Block All Incoming Connections」モードを無効にして、許可された接続を許可


- **使用方法**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

「Block All Incoming Connections」モードの現在の状態を確認


- **使用方法**:

```sh
x mac fw blockall status
```

### x mac fw app

ファイアウォールルール内のアプリケーションを管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | ファイアウォールが管理しているアプリケーションを一覧表示 |
| [x mac fw app add](#x-mac-fw-app-add) | アプリケーションをファイアウォールルールに追加 |
| [x mac fw app rm](#x-mac-fw-app-rm) | 指定したアプリケーションをファイアウォールルールから削除 |


### x mac fw app ls

ファイアウォールが管理しているアプリケーションを一覧表示


- **使用方法**:

```sh
x mac fw app ls
```

### x mac fw app add

アプリケーションをファイアウォールルールに追加


- **使用方法**:

```sh
x mac fw app add <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アプリケーションのパス |


### x mac fw app rm

指定したアプリケーションをファイアウォールルールから削除


- **使用方法**:

```sh
x mac fw app rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アプリケーションのパス |


### x mac fw logging

ファイアウォールのログ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | 現在のログの状態とオプションを表示 |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | ログを有効化 |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | ログを無効化 |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | ログレコードを修正するオプション |


### x mac fw logging status

現在のログの状態とオプションを表示


- **使用方法**:

```sh
x mac fw logging status
```

### x mac fw logging enable

ログを有効化


- **使用方法**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

ログを無効化


- **使用方法**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

ログレコードを修正するオプション


- **使用方法**:

```sh
x mac fw logging opt <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ファイアウォールのログ記録オプション<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

ファイアウォールの「Stealth Mode」を管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | 「Stealth Mode」の現在の状態を確認 |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | 「Stealth Mode」を有効にして、ホストが ping や一部のスキャンに応答しないようにする |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | 「Stealth Mode」を無効化 |


### x mac fw stealth status

「Stealth Mode」の現在の状態を確認


- **使用方法**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

「Stealth Mode」を有効にして、ホストが ping や一部のスキャンに応答しないようにする


- **使用方法**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

「Stealth Mode」を無効化


- **使用方法**:

```sh
x mac fw stealth disable
```