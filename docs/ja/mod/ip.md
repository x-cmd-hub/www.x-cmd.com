---
url: /ja/mod/ip.md
---
# x ip

x ip は、ローカル IP アドレスや指定した IP アドレスの地理的位置を含む IP アドレス情報を取得するために使用します

## 使用例

このマシンのすべての IP アドレスを一覧表示する

```sh
x ip
```

現在の IP アドレスの地理的位置を取得する

```sh
x ip geolite
```

IP アドレス 8.8.8.8 の地理的位置を取得する

```sh
x ip geolite 8.8.8.8
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ip geolite](/ja/mod/ip/geolite.md) | ipinfo.io ウェブサイトを使って IP アドレスの地理的位置を取得する |
| [x ip ls](/ja/mod/ip/ls.md) | このマシンのすべての IP アドレスを一覧表示する |
| [x ip info](/ja/mod/ip/info.md) | IP アドレスの分類属性を表示する。 |
| [x ip c](/ja/mod/ip/c.md) | ifconfig(linux)、ipconfig(windows) を使用して情報を表示する。 |
| [x ip a](/ja/mod/ip/a.md) | 'ip addr' を使用して情報を表示する |
| [x ip cidr](/ja/mod/ip/cidr.md) | CIDR に関する情報を表示する |
| [x ip iter](/ja/mod/ip/iter.md) | サブネット内のすべての IP を列挙する |
| [x ip map](/ja/mod/ip/map.md) | ICMP ping と tcping（ポート 22、80 が既定）を使って IP アドレスを検出する |
| [x ip tps](/ja/mod/ip/tps.md) | tcp リクエストを並列で使ってポートを検出する |
