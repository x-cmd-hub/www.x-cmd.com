---
url: /ja/mod/openclaw/cookbook-8.md
---

# WxWork ロボットを構成

::: danger ⚠️ セキュリティ警告
OpenClaw（旧 Clawdbot）とエージェント関連の機能には、一定のリスクが伴う可能性があります。<br>エージェントが暴走したり、連続して動作し続けたりするのを防ぐため、X-CMD は「最後の手段」ツール [`x gram`](https://x-cmd.com/mod/gram) を用意しています。

このツールは「ブレーキ」として次の操作を実行できます:
- 強制停止: 関連するエージェントプロセスをすべて即座に終了する;
- データ保全: エージェントのメモリデータをアーカイブする;
- 完全クリーンアップ: 元の実行ディレクトリを削除し、自動復旧のリスクをなくす。

関連記事: [[0201] root で clawdbot openclaw を使わないこと! x-cmd 0.7.15 リリース、実行中の Agent をコマンド 1 つで停止](https://x-cmd.com/blog/260201)
:::

このチュートリアルでは、OpenClaw をゼロから構築し、`@wecom/wecom-openclaw-plugin` プラグインで WxWork と OpenClaw を接続して、WxWork 側から直接 OpenClaw に指示を出せるようにする手順を説明します。

## (ステップ 1) WxWork のスマートロボットを作る

1. WxWork クライアントで「Workbench」-「Smart Robot」、さらに「Create Robot」-「Manual Creation」と進み、API モードを選んで作成します

![ロボットを作成](/ja/image/mod/openclaw.8_1.webp)
![API モードを選んで作成](/ja/image/mod/openclaw.8_2.webp)

2. 「Long Connection」方式で作成を選び、**Bot ID** と **Secret** を取得して、後で使えるように保存します

![Long Connection を選んで認証情報を取得](/ja/image/mod/openclaw.8_3.webp)

## (ステップ 2) OpenClaw をインストールして構成

ほとんどの人はすでに OpenClaw をインストールして設定済みなので、ここでは割愛します。まだインストールや設定をしていない場合は、下のリンクの説明に従ってください:

- [初期設定](/ja/mod/openclaw/cookbook-2.md)

## (ステップ 3) WxWork チャネルの追加

取得した Bot ID と Secret を設定します

```bash
x qywx init
```

![ロボットを設定](/ja/image/mod/openclaw.8_4.webp)


WxWork に接続します

```bash
x openclaw --setup qywx
```

![WxWork に接続中](/ja/image/mod/openclaw.8_5.webp)


ロボットにメッセージを送ると、設定用のキーが返ってきます。次のコマンドでロボットをペアリングします:

```bash
x openclaw pairing approve wecom <pairing code>
```

![ペアリング成功の確認](/ja/image/mod/openclaw.8_6.webp)

ペアリングが完了したら、あなたのロブスターとチャットできます

![ロブスターとチャット](/ja/image/mod/openclaw.8_7.webp)
