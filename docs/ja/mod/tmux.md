---
url: /ja/mod/tmux.md
---
# x tmux

よくある作業を手間なくする tmux のラップラッパーです。ターミナルでのセッション・ウィンドウ・ペインの作成、管理、切り替えをより便利なコマンドと適切な既定の動作で提供します。


::: info 'tmux' のオプションを拡張します。
詳細は `tmux --help` を参照してください。
:::

::: tip
引数なし、または `:session` の場合は quickenter を通ります — 自動作成は行われず、存在すれば直接アタッチします。
:::


## 使用方法

```sh
x tmux [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--setup` | x-cmd の tmux 設定を初期化します（初回使用時に一度だけ実行） |
| `--clear` | ~/.tmux.conf から x-cmd のブートストラップ行を削除します |
| `--man` | tmux のマニュアルを表示 |
| `--runmain` | 残りの引数をシステム tmux にそのまま渡します |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tmux :](/ja/mod/tmux/:.md) | tmux セッションに素早く入る（例: `:<session>`） |
| [x tmux load](/ja/mod/tmux/load.md) | JSON/YAML 設定ファイルから tmux のレイアウトを読み込む（既定: ws.{yml,json} / tmux.{yml,json}） |
| [x tmux theme](/ja/mod/tmux/theme.md) | tmux のテーマを管理 (ls / use / unuse / current / --app) |
| [x tmux msg](/ja/mod/tmux/msg.md) | ネイティブ tmux の 'display-message' の短縮形 |
| [x tmux pop](/ja/mod/tmux/pop.md) | ネイティブ tmux の 'display-popup' の短縮形 |
| [x tmux src](/ja/mod/tmux/src.md) | ネイティブ tmux の 'source-file' の短縮形 |
| [x tmux prompt](/ja/mod/tmux/prompt.md) | ネイティブ tmux の 'command-prompt' の短縮形 |
| [x tmux confirm](/ja/mod/tmux/confirm.md) | ネイティブ tmux の 'confirm-before' の短縮形 |
