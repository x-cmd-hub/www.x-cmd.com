---
url: /ja/mod/dns.md
---
# x dns

DNS（ドメイン名システム）設定管理のユーティリティ。

現在の DNS 設定の表示、利用可能な DNS サーバーの一覧表示、

およびシステム上の DNS キャッシュの更新。

## 使用例

現在の DNS 設定を表示する

```sh
x dns
```

現在の DNS 設定を詳細に表示する

```sh
x dns current
```

利用可能なすべての DNS サーバーを一覧表示する

```sh
x dns ls
```

DNS サーバーを JSON 形式で一覧表示する

```sh
x dns ls --json
```

一覧をパイプで出力する（stdout が TTY でない場合は自動的に TSV にフォールバック）

```sh
x dns ls | cat
```

システム上の DNS キャッシュを更新する

```sh
x dns refresh
```

DNS 設定を再読み込みする（設定は変更せず再読み込みのみ）

```sh
x dns reload
```

システム全体の DNS を設定する（デフォルト動作。scutil / すべてのインターフェース / Linux では 3 段フォールバック）

```sh
x dns set 8.8.8.8 1.1.1.1
```

特定の service / connection / interface に DNS を設定する

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

/etc/resolv.conf に直接書き込む（Linux のみ。コンテナや chroot など）

```sh
x dns set --file 8.8.8.8
```

実行せずにコマンドをプレビューする

```sh
x dns set --dry-run 8.8.8.8
```

システム全体の DNS を DHCP に戻す

```sh
x dns reset
```

特定の service / connection / interface を DHCP に戻す

```sh
x dns reset Wi-Fi
```

現在の DNS 状態を 'home-router' として保存する

```sh
x dns backup home-router
```

'home-router' バックアップから DNS を復元する

```sh
x dns restore home-router
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x dns current](/ja/mod/dns/current.md) | 現在の DNS 設定情報を表示する |
| [x dns ls](/ja/mod/dns/ls.md) | 利用可能な DNS サーバーアドレスを一覧表示する |
| [x dns refresh](/ja/mod/dns/refresh.md) | DNS 応答キャッシュをフラッシュする |
| [x dns reload](/ja/mod/dns/reload.md) | DNS 設定を再読み込みする（サービスに設定を再読み込みさせる） |
| [x dns set](/ja/mod/dns/set.md) | DNS サーバーを設定する（デフォルトはシステム全体。ターゲット指定時はそのターゲットを対象） |
| [x dns reset](/ja/mod/dns/reset.md) | DNS を自動 / DHCP の既定値に戻す（デフォルトはシステム全体。ターゲット指定時はそのターゲットを対象） |
| [x dns backup](/ja/mod/dns/backup.md) | 現在の DNS 状態を名前付きバックアップに保存する |
| [x dns restore](/ja/mod/dns/restore.md) | 以前のバックアップから DNS を復元する |
