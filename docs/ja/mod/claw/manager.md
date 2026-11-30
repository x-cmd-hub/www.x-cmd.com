---
url: /ja/mod/claw/manager.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> manager

x claw のデフォルトサブコマンド。コア管理者と対話して、IM プラットフォーム、チャット履歴、定期タスクを管理します。


::: tip x claw と入力するとこのモードに入ります。
対話モードでは複雑な要望をそのまま直接述べてください。例：「x-cmd の GitHub issue を追跡して、更新があれば通知して」。

一括モードなら一文で済みます。例：x claw '飛書グループ今日の重要なメッセージは？'
:::


## 使用例

初回セットアップ — 一言で AI が IM プラットフォームを接続します

```sh
x claw
> "我刚装好，帮我连上微信和飞书群"

```

AI に毎日ニュースを監視させ、関連する内容を通知

```sh
x claw
> "每天早上 8 点帮我扫一遍 Hacker News 和 GitHub Trending，有 AI 相关的推给我"

```

Vibe Coding：開発タスクを AI に任せ、完了したら通知を受け取る

```sh
x claw
> "帮我重构这个模块，不用等我，搞完通知我"
> "issue #123 那个功能，帮我实现一下，后台跑，搞完通知我"

```

クロスプラットフォーム：あるグループをまとめて他のグループへ配信

```sh
x claw
> "把飞书群今天的重要讨论整理成公告，发到企业微信和 Telegram"

```

クイックタスク：議論を1文でまとめてタスクを抽出

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

## 使用方法

```sh
x claw manager
```