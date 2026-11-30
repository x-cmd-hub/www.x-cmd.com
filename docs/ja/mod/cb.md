---
url: /ja/mod/cb.md
---
# x cb

Codeberg のためのコマンドライン 相棒。


::: tip Codeberg のアクセストークンを取得: https://codeberg.org/user/settings/applications
- 対話型環境では `x cb init` で設定を初期化します。設定はローカルに保存されます。
- `x cb --cfg token=<token>` を実行してアクセストークンを追加します。
:::


## 使用方法

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 現在のコマンドで使用される設定ファイルのパス |
| `--profile` &lt;name&gt; |  | 現在のコマンドで使用される設定プロファイルの名前 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションの既定値管理 |
| `--cfg` | cb の設定を管理する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb ddgo](/ja/mod/cb/ddgo.md) | キーワードで Duckduckgo 上で codeberg.org に関する情報を検索する |
| [x cb repo](/ja/mod/cb/repo.md) | リポジトリ管理 |
| [x cb issue](/ja/mod/cb/issue.md) | リポジトリの Issue 管理 |
| [x cb user](/ja/mod/cb/user.md) | ユーザー管理 |
| [x cb org](/ja/mod/cb/org.md) | 組織管理 |
| [x cb team](/ja/mod/cb/team.md) | チーム管理 |
| [x cb notification](/ja/mod/cb/notification.md) | 通知管理 |
| [x cb codeurl](/ja/mod/cb/codeurl.md) | Codeberg のソース URL を取得する |
| [x cb avatar](/ja/mod/cb/avatar.md) | ユーザーアドレスブック管理 |
| [x cb init](/ja/mod/cb/init.md) | 対話モードで設定を初期化する |
| [x cb cl](/ja/mod/cb/cl.md) | `x cb repo clone` のショートカット |
| [x cb pr](/ja/mod/cb/pr.md) | リポジトリのプルリクエスト管理 |
