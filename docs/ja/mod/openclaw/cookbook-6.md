---
url: /ja/mod/openclaw/cookbook-6.md
---

# Feishu ボットを構成

::: danger ⚠️ セキュリティ警告
OpenClaw（旧 Clawdbot）と Agent 関連の機能には、一定のリスクが伴う可能性があります。<br>
Agent が暴走したり、連続して動作し続けたりするのを防ぐため、X-CMD は「最後の手段」ツール [`x gram`](https://x-cmd.com/mod/gram) を用意しています。

このツールは「ブレーキ」として次の操作を実行できます:
- 強制終了: 関連する Agent プロセスをすべて即座に停止する;
- データ保全: Agent のメモリデータをアーカイブする;
- 完全クリーンアップ: 元の実行ディレクトリを削除し、自動復旧のリスクをなくす。

関連記事: [[0201] root で OpenClaw を動かさないこと! X-CMD v0.7.15 リリース: 実行中の Agent をコマンド 1 つで停止](https://x-cmd.com/blog/260201)
:::

このチュートリアルでは、OpenClaw 環境をゼロから構築し、`@m1heng-clawd/feishu` プラグイン組み込んで Feishu と OpenClaw を接続し、Feishu 側から直接 OpenClaw を操作できるようにする手順を説明します。

## (ステップ 1) Feishu ボットを作る

1. Feishu Developer Console を開きます

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. ボットアプリを作成して公開します

![ボットアプリを作成](/ja/image/mod/openclaw.6_1.webp)

3. アプリを開いて AppID と App Secret を取得します

![AppID と App Secret を取得](/ja/image/mod/openclaw.6_2.webp)

4. AppID と App Secret を控えておいてください

![AppID と App Secret を控える](/ja/image/mod/openclaw.6_3.webp)

## (ステップ 2) OpenClaw をインストールして構成

```bash
x openclaw --install
```

OpenClaw の対話式の初期設定画面に入ります

```bash
openclaw onboard
```

使用する AI モデルだけを設定します

![初期設定](/ja/image/mod/openclaw.6_4.webp)

チャットチャネルでは「Skip for now」（今はスキップ）を選びます

![チャットチャネルを選択](/ja/image/mod/openclaw.6_5.webp)

残りの設定は必要に応じて追加してください。

初期設定が完了したら、ウェブのチャット画面に移動してメッセージを送信し、AI モデルが正しく動くか確認します。

![初期設定完了、Web UI を開く](/ja/image/mod/openclaw.6_6.webp)

PS: 上の選択画面が出てこない場合は、サービスの起動に失敗しています。次のコマンドを手動で実行して、サービスを起動しログを確認できます:

```bash
openclaw gateway --port 18789 --verbose
```

ターミナルまたはウェブでメッセージを送信し、設定した AI モデルが正しく動くか確認します。

![メッセージを送信して AI モデルの動作を確認](/ja/image/mod/openclaw.6_7.webp)

## (ステップ 3) `@m1heng-clawd/feishu` プラグインをインストールして Feishu チャネルの追加

```bash
openclaw plugins install @m1heng-clawd/feishu
```

取得した AppID と App Secret を設定します

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Feishu ボットの設定パラメータ](/ja/image/mod/openclaw.6_8.webp)

再起動して変更を反映させます

```bash
openclaw gateway restart
```

Feishu の中でボットアプリを見つけ、チャットを開始します

![Feishu の中でボットアプリを見つけてチャットを開始](/ja/image/mod/openclaw.6_9.webp)

![チャットを開始](/ja/image/mod/openclaw.6_10.webp)

最後に、よく使うコマンドをいくつか紹介します:

```bash
openclaw gateway                 # サービスを起動
openclaw gateway stop            # サービスを停止
openclaw gateway restart         # サービスを再起動
```
