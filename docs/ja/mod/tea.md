---
url: /ja/mod/tea.md
---
# x tea

コマンドラインから gitea の管理を行う


::: tip gitea のアクセストークンを取得: https://gitea.com/user/settings/applications
- 対話環境では `x tea init` で設定を初期化できます。設定はローカルに保存されます
- `x tea --cfg token=<token>` コマンドを実行してアクセストークンを追加することもできます
:::


## 使用方法

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 現在のコマンドが使用する設定ファイルのパス |
| `--profile` &lt;name&gt; |  | 現在のコマンドが使用する設定プロファイル名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションの既定値の管理 |
| `--cfg` | tea の設定管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea ddgo](/ja/mod/tea/ddgo.md) | キーワードで Duckduckgo 上で gitea.com 関連情報を検索する |
| [x tea repo](/ja/mod/tea/repo.md) | リポジトリ管理 |
| [x tea issue](/ja/mod/tea/issue.md) | リポジトリの issue 管理 |
| [x tea user](/ja/mod/tea/user.md) | ユーザー管理 |
| [x tea org](/ja/mod/tea/org.md) | 組織管理 |
| [x tea team](/ja/mod/tea/team.md) | チーム管理 |
| [x tea notification](/ja/mod/tea/notification.md) | 通知管理 |
| [x tea avatar](/ja/mod/tea/avatar.md) | ユーザーアドレス帳の管理 |
| [x tea init](/ja/mod/tea/init.md) | 対話モードで設定を初期化する |
| [x tea cl](/ja/mod/tea/cl.md) | `x tea repo clone` の短縮形 |
