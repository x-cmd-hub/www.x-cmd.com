---
url: /ja/mod/openclaw.md
---
# x openclaw

OpenClaw は、自分のデバイス上でローカルに動作するパーソナル AI アシスタントです。

このモジュールはワンクリックの環境初期化を提供し、OpenClaw とその最新の依存関係を自動検出・自動インストールします。

プロジェクト: https://github.com/openclaw/openclaw

## 使用例

OpenClaw と最新バージョンに必要なすべての依存関係をインストールする。

```sh
x openclaw --install
```

OpenClaw を WXwork と連携するよう設定する

```sh
x openclaw --setup qywx
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openclaw --install](/ja/mod/openclaw/--install.md) | OpenClaw と最新の依存関係をインストールする。 |
| [x openclaw --uninstall](/ja/mod/openclaw/--uninstall.md) | バイナリ、ゲートウェイサービス、設定ファイル、ワークスペースを含め OpenClaw をアンインストールする。 |
| [x openclaw --setup](/ja/mod/openclaw/--setup.md) | OpenClaw のモデルやチャットソフトなどをすばやく設定する。 |
| [x openclaw service](/ja/mod/openclaw/service.md) | Gateway サービスの管理 |
