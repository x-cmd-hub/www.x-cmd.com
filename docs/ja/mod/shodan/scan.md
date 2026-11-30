---
url: /ja/mod/shodan/scan.md
---
# x shodan scan

スキャン管理

## 使用例

作成されたすべてのスキャン一覧を対話型 UI で表示する

```sh
x shodan scan ls
```

作成されたすべてのスキャン一覧をターミナルテーブルで表示する

```sh
x shodan scan ll
```

指定された ID に基づいてスキャン情報を取得する。

```sh
x shodan scan info <scan ID>
```

Shodan がインターネット上でクロールしているすべてのポートを一覧表示する

```sh
x shodan scan port
```

Shodan 経由のオンデマンドインターネットスキャンで使用できるすべてのプロトコルを一覧表示する

```sh
x shodan scan protocol
```

IP アドレス 8.8.8.8 と 1.1.1.1 の 53/dns-udp ポートと 443/https ポートの情報を取得する

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Shodan を使用してインターネット上の 443 ポートと https プロトコルをクロールする

```sh
x shodan scan add --protocol https --port 443
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | 作成されたすべてのスキャン一覧を対話型 UI で表示する |
| [x shodan scan ll](#x-shodan-scan-ll) | 作成されたすべてのスキャン一覧をターミナルテーブルで表示する |
| [x shodan scan port](#x-shodan-scan-port) | Shodan がインターネット上でクロールしているすべてのポートを一覧表示する |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Shodan 経由のオンデマンドインターネットスキャンで使用できるすべてのプロトコルを一覧表示する |
| [x shodan scan info](#x-shodan-scan-info) | 指定された ID に基づいてスキャン情報を取得する。 |
| [x shodan scan create](#x-shodan-scan-create) | Shodan に IP アドレスやネットワークブロックのクロールを要求する |
| [x shodan scan add](#x-shodan-scan-add) | Shodan を使用してインターネット上の特定のポートとプロトコルをクロールする |


### x shodan scan ls

作成されたすべてのスキャン一覧を対話型 UI で表示する


- **使用方法**:

```sh
x shodan scan ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力する |
| `--csv` | 生の CSV データを出力する |
| `--app` | 対話型 UI でデータを表示する |


### x shodan scan ll

作成されたすべてのスキャン一覧をターミナルテーブルで表示する


- **使用方法**:

```sh
x shodan scan ll
```

### x shodan scan port

Shodan がインターネット上でクロールしているすべてのポートを一覧表示する


- **使用方法**:

```sh
x shodan scan port
```

### x shodan scan protocol

Shodan 経由のオンデマンドインターネットスキャンで使用できるすべてのプロトコルを一覧表示する


- **使用方法**:

```sh
x shodan scan protocol
```

### x shodan scan info

指定された ID に基づいてスキャン情報を取得する。


- **使用方法**:

```sh
x shodan scan info
```

### x shodan scan create

Shodan に IP アドレスやネットワークブロックのクロールを要求する


- **使用方法**:

```sh
x shodan scan create <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | IP アドレスを指定する |


### x shodan scan add

Shodan を使用してインターネット上の特定のポートとプロトコルをクロールする


- **使用方法**:

```sh
x shodan scan add [OPTIONS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--protocol` |  | ポートを調べる際に使用するプロトコルの名前 |
| `--port` |  | Shodan がインターネットをクロールするポート。 |
