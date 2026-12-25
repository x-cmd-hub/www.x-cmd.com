---
url: /ja/mod/notify/cookbook-1.md
---

# 通知だけじゃない — AI Agent に自分から知らせてもらう

ビルドが何時間も走っているのに、別のウィンドウに切り替えた拍子に確認を忘れること、ないですか。AI Agent がバックグラウンドで数分間黙々と作業していても、終わったかどうかが分かりません。それらすべてを `x notify` 一行で解決できます。

`x notify` は macOS、Linux、Windows / WSL で動くクロスプラットフォームのデスクトップ通知ツールです。システムを自動で判別し、対応するネイティブの通知バックエンド (osascript / notify-send / PowerShell) を呼び出すので、どんな場面でもシステム通知を表示できます。

でも本当の価値はそこだけではありません。**AI Agent がタスクの完了を自分から通知してくれる**こと、それが `x notify` の本質です。

## クイックスタート

### 基本的な通知を送る

通知内容を渡すだけです。タイトルは既定で `X-CMD Notify` になります:

```bash
x notify "ビルド完了"
```

### 通知のタイトルをカスタマイズする

`--title`（または `-t`）で、通知が一目で分かるタイトルを設定します:

```bash
x notify --title "Build" "ビルド完了"
```

### カスタムアイコンを使う

Linux と Windows では、`--icon`（または `-i`）でアイコンのパスを指定できます:

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "タスク完了"
```

## AI Agent に通知を送らせる

AI Agent が長いタスクを実行している間、ずっとターミナルを見張っていることはできません。Agent は黙って作業を終わえるだけで、フィードバックのループがありません。自分で確認に行かない限り、終わったことを知ることができません。`x notify` はこの隙間を埋めます。Agent が完了時にシステム通知を表示し、どのウィンドウにいても気づけるようにします。

シェル実行機能を持つ AI Agent（OpenClaw、Claude Code、Cursor、Windsurf など）なら、どれでも `x notify` を直接呼び出せます。追加の設定は不要です。

### OpenClaw

OpenClaw のスキル定義の末尾に通知の呼び出しを追加しておくと、タスクが完了したときに自動で通知を受け取れます:

```text
すべてのステップを完了したら、次のコマンドを実行して通知を送ってください:
x notify --title "OpenClaw" "タスク {task_name} が完了しました"
```

### Claude Code

Claude Code はシェルツールを使えるので、会話の中に指示するだけでいいです:

```text
今週のプロジェクトレポートを作成し、完了したら x notify で通知してください
```

Claude Code はタスクの終わりに `x notify --title "X-CMD Notify" "週次レポートを生成しました"` を自動で実行します。

もっと自動化したいなら、`CLAUDE.md` にフックのルールを書いておき、長いタスクのたびに Claude Code が通知するようにできます。`/skill` の定義に直接通知のロジックを埋め込むこともできます。

## FAQ

### Q: macOS で `--icon` が効かないのはなぜですか？

macOS の `osascript display notification` はカスタムアイコンのパラメータに対応していません。`--icon` は macOS では黙って無視されます。このフラグが有効なのは Linux (notify-send) と Windows (PowerShell) だけです。

### Q: Linux で notify-send が見つからない場合は？

`notify-send` は `libnotify` パッケージの一部です。ディストリビューションに合わせてインストールしてください:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: AI Agent（OpenClaw / Claude Code）に通知を送らせるには？

Agent の prompt やスキル定義に直接 `x notify` のコマンドを書いてください。Agent がシェルツールを使える場合、通知は自動で呼び出されます。代表的な使い方は次のとおりです:

```bash
# コマンドを連結する書き方
x claude -p "長いタスク" && x notify --title "Agent" "done"

# 直接書き込む方式（prompt に記載）
タスクを完了したら x notify --title "Agent タスク" "タスク完了" を実行して
```

### Q: メッセージに特殊な文字（引用符、バックスラッシュ）が含まれる場合は？

心配する必要はありません。`x notify` は `msg` と `title` の中の引用符とバックスラッシュを自動的にエスケープし、各プラットフォームの通知インターフェースに合わせます。そのまま渡すだけで、手動での処理は不要です。

### Q: Windows WSL 下でも動作しますか？

はい。WSL 下では `x notify` が PowerShell 経由で Windows ネイティブの通知を送るため、特別な設定なしでそのまま動きます。
