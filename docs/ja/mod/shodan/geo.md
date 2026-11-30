---
url: /ja/mod/shodan/geo.md
---
# x shodan geo

異なる地理領域のクラウドサーバーから ping コマンドや DNS リクエストを送信します。

## 使用例

複数の地理的な場所からターゲットホスト 8.8.8.8 への ping クエリ

```sh
x shodan geo ping 8.8.8.8
```

複数の地理的な場所からターゲットホスト 8.8.8.8 への ping クエリ

```sh
x shodan geo geoping 8.8.8.8
```

複数の地理的な場所からターゲットホスト google.com への DNS クエリ

```sh
x shodan geo dns google.com
```

クラウド上からのターゲットホスト google.com への DNS クエリ

```sh
x shodan geo dns1 google.com
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan geo ping](#x-shodan-geo-ping) | 複数の地理的な場所から対象ホストに ping を実行 (この API はおそらく動作しません) |
| [x shodan geo geoping](#x-shodan-geo-geoping) | 複数の地理的な場所から対象ホストに ping を実行 |
| [x shodan geo dns](#x-shodan-geo-dns) | クラウド上で対象ホストの DNS クエリを実行 |
| [x shodan geo dns1](#x-shodan-geo-dns1) | 複数の地理的な場所から対象ホストの DNS クエリを実行 |


### x shodan geo ping

複数の地理的な場所から対象ホストに ping を実行 (この API はおそらく動作しません)


- **使用方法**:

```sh
x shodan geo ping <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | IP |


### x shodan geo geoping

複数の地理的な場所から対象ホストに ping を実行


- **使用方法**:

```sh
x shodan geo geoping <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | IP |


### x shodan geo dns

クラウド上で対象ホストの DNS クエリを実行


- **使用方法**:

```sh
x shodan geo dns <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ドメイン |


### x shodan geo dns1

複数の地理的な場所から対象ホストの DNS クエリを実行


- **使用方法**:

```sh
x shodan geo dns1 <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ドメイン |
