---
url: /ja/mod/wifi.md
---
# x wifi

WiFi ツール：複数のモード（x wifi、x wifi info、x wifi stat、x wifi scan、x wifi connect など）、クロスプラットフォーム、TTY カラー出力


::: tip 複数モードを備えた WiFi ツール:
- "x wifi"（デフォルト = sum）: インターフェースハードウェア情報 + 利用可能なすべてのネットワーク表
- "x wifi info": WiFi アダプターのハードウェア情報（カードタイプ、MAC、ファームウェア、PHY モード）
- "x wifi stat": 利用可能なすべてのネットワークのコンパクトな表（現在 + スキャン済み）、

  現在のネットワークには * が付き、"x disk stat" と同様
- "x wifi scan": 近くのネットワークをスキャンし、SAVED 列に既知のネットワークを表示
- "x wifi connect": WiFi ネットワークに接続する
- "x wifi enable/disable": WiFi をオン/オフにする
- "x wifi prefer": 保存済み/優先ネットワークを管理する

クロスプラットフォーム (macOS/Linux/Windows) で TTY カラーに対応。
:::


## 使用例

例: WiFi の完全な概要を表示 (info + ネットワーク表)

```sh
x wifi
```

例: キャッシュの強制更新、WiFi 情報を再取得

```sh
x wifi info --fresh
```

例: 利用可能なすべてのネットワーク表を表示

```sh
x wifi stat
```

例: 近くの WiFi ネットワークをスキャン

```sh
x wifi scan
```

例: セキュリティ保護されたネットワークに接続

```sh
x wifi connect MyNetwork mypassword
```

例: 保存済みネットワークを一覧表示

```sh
x wifi prefer ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x wifi sum](/ja/mod/wifi/sum.md) | WiFi の完全な概要を表示する (単に "x wifi" を実行するのと同じ)。 |
| [x wifi info](/ja/mod/wifi/info.md) | WiFi アダプターのハードウェア情報。--simple でインターフェース/カード/MAC/ステータスのみ表示。 |
| [x wifi stat](/ja/mod/wifi/stat.md) | 利用可能なすべてのネットワークのコンパクトな表。信号の色: 緑/シアン/黄/赤。 |
| [x wifi scan](/ja/mod/wifi/scan.md) | 近くのネットワークをスキャン。SSID、PHY、チャンネル、セキュリティ、SAVED (*=既知)、信号を表示。 |
| [x wifi connect](/ja/mod/wifi/connect.md) | SSID で WiFi に接続する。セキュリティ保護されたネットワークはパスワードを指定。 |
| [x wifi enable](/ja/mod/wifi/enable.md) | WiFi をオンにする。 |
| [x wifi disable](/ja/mod/wifi/disable.md) | WiFi をオフにする。 |
| [x wifi prefer](/ja/mod/wifi/prefer.md) | 保存済みネットワークを管理。ls: 一覧, forget &lt;SSID&gt;: 削除。 |
