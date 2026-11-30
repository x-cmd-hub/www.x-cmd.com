---
url: /ja/mod/kimi.md
---
# x kimi

kimi-cli は、Moonshot AI が開発したオープンソースのコマンドライン AI アシスタントであり、従来のターミナル操作とスマートなコーディング支援を无缝に組み合わせたものです。

この強化モジュールは kimi-cli 専用に構築されており、インストール、アップグレード、アンインストールを含む CLI ツールの操作しやすさを実現します。

## 使用例

Kimi Code を使う

```sh
x kimi
```

Kimi Code を使う

```sh
x kimi --upgrade
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x kimi --install](/ja/mod/kimi/--install.md) | uv パッケージマネージャーと Python 3.13 を使用して kimi-cli をインストールする |
| [x kimi --upgrade](/ja/mod/kimi/--upgrade.md) | kimi-cli を最新バージョンにアップグレードする |
| [x kimi --uninstall](/ja/mod/kimi/--uninstall.md) | kimi-cli ツールと関連依存関係をアンインストールする |
| [x kimi init](/ja/mod/kimi/init.md) | 対話モードで設定を初期化する |
| [x kimi --cur](/ja/mod/kimi/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x kimi --cfg](/ja/mod/kimi/--cfg.md) | 設定管理。apikey やリクエストの既定のプロキシなどの設定を管理できます |
| [x kimi --](/ja/mod/kimi/--.md) | kimi-cli コマンドを実行し、未インストールの場合は自動的にインストールする |
