---
url: /ja/mod/mac/proxy.md
---
# x mac proxy

Wi-Fi ネットワークのプロキシ設定を管理。'x mac wifi proxy' のショートカット。

## 使用例

現在の Wi-Fi ネットワークプロキシの状態を表示

```sh
m proxy
```

Wi-Fi ネットワークプロキシを有効にしてプロキシを 127.0.0.1:8080 に設定

```sh
m proxy enable 127.0.0.1:8080
```

Wi-Fi ネットワークプロキシを有効にしてプロキシを 127.0.0.1:8080 に設定

```sh
m proxy enable 8080
```

Wi-Fi ネットワークプロキシを無効化

```sh
m proxy disable
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mac proxy status](#x-mac-proxy-status) | 現在の Wi-Fi ネットワークプロキシの状態を表示 |
| [x mac proxy enable](#x-mac-proxy-enable) | Wi-Fi ネットワークプロキシを有効にしてプロキシサーバーとポートを設定 |
| [x mac proxy disable](#x-mac-proxy-disable) | Wi-Fi ネットワークプロキシを無効化 |


### x mac proxy status

現在の Wi-Fi ネットワークプロキシの状態を表示


- **使用方法**:

```sh
x mac proxy status
```

### x mac proxy enable

Wi-Fi ネットワークプロキシを有効にしてプロキシサーバーとポートを設定


- **使用方法**:

```sh
x mac proxy enable <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | プロキシサーバーとポートは &lt;server ip&gt;:&lt;port&gt; 形式、または &lt;port&gt; のみで指定してください |


### x mac proxy disable

Wi-Fi ネットワークプロキシを無効化


- **使用方法**:

```sh
x mac proxy disable
```