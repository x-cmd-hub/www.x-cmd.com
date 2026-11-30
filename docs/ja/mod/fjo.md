---
url: /ja/mod/fjo.md
---
# x fjo

コマンドラインから forgejo の作業を管理


::: tip 対話環境では `x fjo init` で初期化でき、設定はローカルに保存されます
`x fjo --cfg token=<token>` を実行してアクセストークンを追加することもできます
:::


## 使用方法

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 現在のコマンドで使用する設定ファイルのパス |
| `--profile` &lt;name&gt; |  | 現在のコマンドで使用する設定プロファイルの名前 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションの既定値管理 |
| `--cfg` | fjo の設定管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo](/ja/mod/fjo/repo.md) | リポジトリ管理 |
| [x fjo issue](/ja/mod/fjo/issue.md) | リポジトリの Issue 管理 |
| [x fjo user](/ja/mod/fjo/user.md) | ユーザー管理 |
| [x fjo org](/ja/mod/fjo/org.md) | 組織管理 |
| [x fjo team](/ja/mod/fjo/team.md) | チーム管理 |
| [x fjo notification](/ja/mod/fjo/notification.md) | 通知管理 |
| [x fjo avatar](/ja/mod/fjo/avatar.md) | ユーザーアドレス帳管理 |
| [x fjo init](/ja/mod/fjo/init.md) | 対話モードで設定を初期化する |
| [x fjo cl](/ja/mod/fjo/cl.md) | `x fjo repo clone` のショートカット |
| [x fjo pr](/ja/mod/fjo/pr.md) | リポジトリのプルリクエスト管理 |
