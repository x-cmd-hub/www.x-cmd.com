---
url: /ja/mod/openclaw/cookbook-1.md
---

# openclaw をクイックインストール

::: danger
⚠️ セキュリティ上の注意
OpenClaw（以前は Clawdbot と呼ばれていました）とそのエージェント関連の機能には、ある程度のリスクが伴います。エージェントの暴走や継続的な動作を防ぐため、X-CMD は「最後の手段」のツール [`x gram`](https://x-cmd.com/mod/gram) を提供しています。

このツールは「緊急ブレーキ」として、次のような操作を実行できます:
- 強制遮断: 関連するすべてのエージェントプロセスを即座に終了する
- データ保全: エージェントのメモリデータをアーカイブする
- 完全クリーンアップ: 元の実行ディレクトリを消去し、自動復旧のリスクを取り除く

関連記事: [[0201] root で clawdbot openclaw を使わないでください！x-cmd 0.7.15 公開、実行中の Agent を一度に停止するコマンド](https://x-cmd.com/blog/260201)
:::

## クイックプレビュー

```bash
# x-cmd をまだインストールしていない場合は、このコマンドを実行してください
eval "$(curl https://get.x-cmd.com)"

# macOS を使っていて brew がない場合は、先に brew をインストールできます
x install brew

# openclaw と、よく使うスキルに必要なコマンドや環境の最新バージョンをインストールします
x openclaw --install
```

## 詳しい解説

### x-cmd をまだインストールしていないなら、ターミナルを開いてください:

x-cmd は人が使うにも AI が使うにも力強い機能を持つ、コマンドラインのアールインワンツール集です。多くのツールのインストール方法も楽になります。

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
まだインストール方法がわからない場合は、https://x-cmd.com/start を参照してください
:::

openclaw モジュールを使うには x-cmd の新しいバージョンが必要な場合があるので、次を実行してください:

```bash
x upgrade beta
```

### clawdbot/openclaw をインストールする

clawdbot/openclaw をより使いやすくするため、openclaw モジュールを用意しました。ユーザーはワンクリックでインストールして使えます:

```bash
x openclaw --install
```

![openclaw-install](/ja/image/mod/openclaw.1_1.webp)

::: warning
このコマンドは openclaw に加えて、openclaw の実行に必要なよく使うコマンドツール（通信ツールなど）もインストールします。また macOS を使っている場合は、brew 経由で macOS 固有のツールもインストールします
:::

brew がない場合は `x i brew` を実行すると brew をすばやくインストールできます:

![install-brew](/ja/image/mod/openclaw.1_2.webp)

## 次のステップ -- 設定

::: info
心配はいりません。これも簡単ですが、気長に進めてください
:::
