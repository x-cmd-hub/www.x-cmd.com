---
url: /ja/mod/hotkey.md
---
# x hotkey

Bash/Zsh で便利なウィジェットにキーボードショートカットを割り当てる



  co (Ctrl+X):          「command not found」エラーを AI に送って解決依靠する

  fzf-history (Ctrl+R): FZF でコマンド履歴を曖昧検索する

  fzf-file (Ctrl+T):    FZF でファイルを対話的に検索する

  fzf-cd (Alt+C):       FZF でディレクトリをすばやく移動する


::: tip
Bash と Zsh の環境のみサポート
:::


## 使用例

co ウィジェットを一時的に試す。Ctrl+X で AI のヘルプを呼び出す

```sh
x hotkey try co
```

ショートカットを恒久的に有効化。Ctrl+R 履歴、Ctrl+T ファイル、Alt+C ディレクトリ

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

起動時に読み込む部件から fzf-cd を外す。今は使えるが、シェルを再起動すると Alt+C は無効になる

```sh
x hotkey unuse fzf-cd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hotkey try](/ja/mod/hotkey/try.md) | ショートカットを一時的に試す。シェルを再起動すると失効する |
| [x hotkey use](/ja/mod/hotkey/use.md) | ショートカットを恒久的に有効にする |
| [x hotkey unuse](/ja/mod/hotkey/unuse.md) | 起動時の部件リストからショートカットを外す（現在のセッションでは有効、シェルを再起動すると無効） |
| [x hotkey co](/ja/mod/hotkey/co.md) | AI アシスタント部件の設定 |
