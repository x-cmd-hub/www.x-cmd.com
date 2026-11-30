---
url: /ja/mod/arp.md
---
# x arp

このモジュールはローカルシステムの ARP キャッシュテーブルを表示するために使用され、CSV、TSV、TUI アプリの 3 つの出力形式に対応しています。

TSV/CSV のヘッダー情報は次のとおりです: ip, mac, if, suspicious, scope, type

## 使用例

これは 'x arp --auto' と同等です。このモードでは、標準出力が端末 (tty) に接続されている場合は対話モードが開始され、そうでない場合は TSV 形式で出力されます。

```sh
x arp
```

不完全な状態のままのエントリを含む、すべての ARP テーブルを表示する

```sh
x arp --all
```

MAC アドレスに関連付けられた製造元や組織の情報を表示しない

```sh
x arp --no-vendor
```

ARP キャッシュテーブルを csv 形式で表示する

```sh
x arp --csv
```

ARP キャッシュテーブルを tsv 形式で表示する

```sh
x arp --tsv
```

tui アプリで ARP キャッシュテーブルを確認する

```sh
x arp --app
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x arp ls](/ja/mod/arp/ls.md) | ARP テーブルの取得 |
