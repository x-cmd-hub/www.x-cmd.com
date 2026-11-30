---
url: /ja/mod/host.md
---
# x host

/etc/hosts ファイルを介してローカルホスト名から IP アドレスへの対応を管理します。

自動バックアップと sudo 権限処理を伴う安全な編集を提供します。


::: tip 'x host' または 'x host app' でページ分割された対話的表示を行います
'x host cat' でパイプスクリプト内で完全な出力を取得します

編集には /etc/hosts に対する sudo 権限が必要です
:::


## 使用例

例: TTY に応じてページ分割してホストを表示する

```sh
x host
```

例: すべてのホスト名マッピングを表示する（パイプ向き）

```sh
x host cat
```

例: localhost の IP アドレスを取得する

```sh
x host get localhost
```

例: ローカル開発ドメインのマッピングを追加する

```sh
x host ed myapp.local=192.168.1.100
```

例: ホスト名のマッピングを削除する

```sh
x host ed -myapp.local
```

例: ホストの対話的なファジー検索

```sh
x host fz
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x host cat](/ja/mod/host/cat.md) | hosts ファイルの内容を表示する |
| [x host get](/ja/mod/host/get.md) | ホスト名の IP アドレスを取得する |
| [x host ed](/ja/mod/host/ed.md) | hosts ファイルのエントリを編集する |
| [x host fz](/ja/mod/host/fz.md) | ホストの対話的なファジー検索 |
| [x host app](/ja/mod/host/app.md) | TTY に応じてページ分割してホストを表示する |
