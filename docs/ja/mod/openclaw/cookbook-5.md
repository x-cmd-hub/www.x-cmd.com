---
url: /ja/mod/openclaw/cookbook-5.md
---

# Telegram ボットを構成

::: danger ⚠️ セキュリティ警告
OpenClaw（旧 Clawdbot）と Agent 関連の機能には、本質的なリスクが伴う可能性があります。<br>
Agent が暴走したり、予期せず動き続けたりするのを防ぐため、X-CMD は「フェイルセーフ」ツール [`x gram`](https://x-cmd.com/mod/gram) を用意しています。

このツールは「ブレーキ」として次の操作を実行できます:
- 強制終了: 関連する Agent プロセスをすべて即座に停止する;
- データ保全: Agent のメモリデータをアーカイブする;
- 完全クリーンアップ: 元の実行ディレクトリを削除し、自動復旧のリスクをなくす。

関連記事: [[0201] root で OpenClaw を動かさないこと! X-CMD v0.7.15 リリース: 実行中の Agent をコマンド 1 つで停止](https://x-cmd.com/blog/260201)
:::

このチュートリアルでは、openclaw 環境をゼロから構築し、Telegram ボットをチャットの入口として結び付ける手順を説明します。

## (ステップ 1) Telegram ボットを作る

1. [BotFather](https://t.me/botfather) チャンネルを追加します

2. /newbot コマンドを送り、表示された指示に従ってボットの名前とユーザー名を設定します（名前は「bot」で終わっている必要があります）。
- 作成に成功すると、BotFather が API Token を表示します。コピーして保存してください。

![BotFather](/ja/image/mod/openclaw.5_1.webp)

## (ステップ 2) openclaw をインストールして構成

```bash
x openclaw --install
```

openclaw の対話式の初期設定画面に入ります

```bash
x openclaw onboard
```

使用する AI モデルだけを設定します

![初期設定](/ja/image/mod/openclaw.6_4.webp)

チャットチャネルに「Telegram」を選び、Telegram ボットのトークンを入力します。

![Telegram チャットチャネルを選択](/ja/image/mod/openclaw.5_2.webp)

残りの設定は必要に応じて追加してください。

初期設定が完了したら、ウェブのチャット画面に移動してメッセージを送信し、AI モデルが正しく動くか確認します。

![初期設定完了、Web UI を開く](/ja/image/mod/openclaw.6_6.webp)

PS: 上の選択画面が出てこない場合は、サービスの起動に失敗しています。次のコマンドを手動で実行して、サービスを起動しログを表示できます。

```bash
# 正常に起動しない場合は、次のコマンドを実行
x openclaw gateway --port 18789 --verbose # ターミナルを閉じるとサービスも停止します

# バックグラウンドでサービスを起動
x openclaw gateway --port 18789 --verbose & # ターミナルを閉じてもサービスは動き続けます
```

ターミナルまたはウェブでメッセージを送信し、設定した AI モデルが正しく動くか確認します。

![メッセージを送信して AI モデルの動作を確認](/ja/image/mod/openclaw.6_7.webp)

## Telegram ボットを openclaw とペアリング

- 既定では openclaw ボットは公開ボットではありません。通常どおり使う前に、メッセージでペアリングする必要があります。
1. Telegram ボットのチャットで /start を送信します。ボットがペアリングコードを返してくるので、表示された案内に従って次のコマンドを実行します。
```bash
openclaw pairing approve telegram <code>
```
![Telegram のペアリングコード](/ja/image/mod/openclaw.5_3.webp)

![openclaw のペアリング結果](/ja/image/mod/openclaw.5_4.webp)

2. これで全部の手順が完了です。あとは AI ボットと楽しく話を始めるだけです。

![チャットを始める](/ja/image/mod/openclaw.5_5.webp)


最後に、よく使うコマンドをいくつか紹介します:

```bash
openclaw gateway                 # サービスを起動
openclaw gateway stop            # サービスを停止
openclaw gateway restart         # サービスを再起動
```
