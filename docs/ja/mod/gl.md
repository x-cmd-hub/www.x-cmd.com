---
url: /ja/mod/gl.md
---
# x gl

コマンドラインから GitLab の作業を管理する


::: tip GitLab のアクセストークンを取得: https://gitlab.com/-/profile/personal_access_tokens
- 対話モードでは `x gl --init` で設定を初期化できます。設定はローカルに保存されます。
- コマンド `x gl --cfg token=<token>` を実行してアクセストークンを追加します。
:::


## 使用方法

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 現在のコマンドで使用される設定ファイルのパス |
| `--profile` &lt;name&gt; |  | 現在のコマンドで使用される設定プロファイル名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在セッションのデフォルト値管理 |
| `--cfg` | gl の設定管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo](/ja/mod/gl/repo.md) | リポジトリ管理 |
| [x gl issue](/ja/mod/gl/issue.md) | イシュー管理 |
| [x gl user](/ja/mod/gl/user.md) | ユーザー管理 |
| [x gl group](/ja/mod/gl/group.md) | グループ管理 |
| [x gl deploy](/ja/mod/gl/deploy.md) | デプロイ管理 |
| [x gl snippet](/ja/mod/gl/snippet.md) | スニペット管理 |
| [x gl subgroup](/ja/mod/gl/subgroup.md) | サブグループ管理 |
| [x gl avatar](/ja/mod/gl/avatar.md) | ユーザーアドレス帳管理 |
| [x gl codeurl](/ja/mod/gl/codeurl.md) | GitLab のソース URL を取得 |
| [x gl init](/ja/mod/gl/init.md) | 対話モードで設定を初期化する |
| [x gl cl](/ja/mod/gl/cl.md) | `x gl repo clone` の短縮形 |
| [x gl ddgo](/ja/mod/gl/ddgo.md) | DuckDuckGo で GitLab 関連情報を検索する |
| [x gl mr](/ja/mod/gl/mr.md) | `x gl repo mr` の短縮形 |
