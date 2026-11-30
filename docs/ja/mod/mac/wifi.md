---
url: /ja/mod/mac/wifi.md
---
# x mac wifi

Wi-Fi の管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac wifi scan](#x-mac-wifi-scan) | すべての Wi-Fi インターフェースと近くの利用可能な Wi-Fi ネットワークをスキャン |
| [x mac wifi status](#x-mac-wifi-status) | Wi-Fi の状態を取得 |
| [x mac wifi enable](#x-mac-wifi-enable) | Wi-Fi を有効化 |
| [x mac wifi disable](#x-mac-wifi-disable) | Wi-Fi を無効化 |
| [x mac wifi connect](#x-mac-wifi-connect) | 指定した Wi-Fi ネットワークに接続 |
| [x mac wifi prefer](#x-mac-wifi-prefer) | 管理対象の作成済み/記憶された Wi-Fi |
| [x mac wifi proxy](#x-mac-wifi-proxy) | Wi-Fi ネットワークのプロキシ設定を管理 |


### x mac wifi scan

すべての Wi-Fi インターフェースと近くの利用可能な Wi-Fi ネットワークをスキャン


- **使用方法**:

```sh
x mac wifi scan
```

### x mac wifi status

Wi-Fi の状態を取得


- **使用方法**:

```sh
x mac wifi status
```

### x mac wifi enable

Wi-Fi を有効化


- **使用方法**:

```sh
x mac wifi enable
```

### x mac wifi disable

Wi-Fi を無効化


- **使用方法**:

```sh
x mac wifi disable
```

### x mac wifi connect

指定した Wi-Fi ネットワークに接続


- **使用方法**:

```sh
x mac wifi connect <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Wi-Fi 名前 |
| `#2` | Wi-Fi パスワード |


### x mac wifi prefer

管理対象の作成済み/記憶された Wi-Fi


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac wifi prefer ls](#x-mac-wifi-prefer-ls) | 作成済み/記憶された Wi-Fi ネットワークを一覧表示 |
| [x mac wifi prefer forget](#x-mac-wifi-prefer-forget) | 作成済み/記憶された Wi-Fi ネットワークを削除 |


### x mac wifi prefer ls

作成済み/記憶された Wi-Fi ネットワークを一覧表示


- **使用方法**:

```sh
x mac wifi prefer ls
```

### x mac wifi prefer forget

作成済み/記憶された Wi-Fi ネットワークを削除


- **使用方法**:

```sh
x mac wifi prefer forget <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Wi-Fi 名前 |


### x mac wifi proxy

Wi-Fi ネットワークのプロキシ設定を管理


- **使用例**:

現在の Wi-Fi ネットワークプロキシの状態を表示

```sh
x mac wifi proxy
```

Wi-Fi ネットワークプロキシを有効にしてプロキシを 127.0.0.1:8080 に設定

```sh
x mac wifi proxy enable 127.0.0.1:8080
```

Wi-Fi ネットワークプロキシを有効にしてプロキシを 127.0.0.1:8080 に設定

```sh
x mac wifi proxy enable 8080
```

Wi-Fi ネットワークプロキシを無効化

```sh
x mac wifi proxy disable
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mac wifi proxy status](#x-mac-wifi-proxy-status) | 現在の Wi-Fi ネットワークプロキシの状態を表示 |
| [x mac wifi proxy enable](#x-mac-wifi-proxy-enable) | Wi-Fi ネットワークプロキシを有効にしてプロキシサーバーとポートを設定 |
| [x mac wifi proxy disable](#x-mac-wifi-proxy-disable) | Wi-Fi ネットワークプロキシを無効化 |


### x mac wifi proxy status

現在の Wi-Fi ネットワークプロキシの状態を表示


- **使用方法**:

```sh
x mac wifi proxy status
```

### x mac wifi proxy enable

Wi-Fi ネットワークプロキシを有効にしてプロキシサーバーとポートを設定


- **使用方法**:

```sh
x mac wifi proxy enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロキシサーバーとポートは &lt;server ip&gt;:&lt;port&gt; 形式、または &lt;port&gt; のみで指定してください |


### x mac wifi proxy disable

Wi-Fi ネットワークプロキシを無効化


- **使用方法**:

```sh
x mac wifi proxy disable
```