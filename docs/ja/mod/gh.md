---
url: /ja/mod/gh.md
---
# x gh

コマンドラインから GitHub の作業を管理する


::: tip GitHub アクセストークンの取得: https://github.com/settings/tokens
- 対話型環境では `x gh init` で設定を初期化できます。設定はローカルに保存されます。
- `x gh --cfg token=<token>` を実行してアクセストークンを追加することもできます
:::


## 使用例

現在のユーザー情報を取得する

```sh
x gh user info
```

対話型 UI で現在のユーザーのリポジトリを表示する

```sh
x gh repo app
```
## はじめに



gh モジュールは、x-cmd チームが GitHub API を用いて GitHub CLI モジュールを Shell と AWK でまとめたもので、GitHub のワークフローを軽量かつ効率的に管理することを目的としています。


- x-cmd のモジュール之一的 gh モジュールは、導入してすぐ使える機能と親切なコマンドライン自動補完を提供します。
- gh モジュールのコマンド設計は x-cmd CLI の原則に従うため、他の x-cmd CLI ツールとの一貫性が保たれます。
- x-cmd の TUI 仕組みを使い、一貫して扱いやすいコマンドライン操作画面を提供します。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo](/ja/mod/gh/repo.md) | リポジトリ管理 |
| [x gh issue](/ja/mod/gh/issue.md) | リポジトリの issue 管理 |
| [x gh pr](/ja/mod/gh/pr.md) | リポジトリのプルリクエスト管理 |
| [x gh action](/ja/mod/gh/action.md) | GitHub Action 管理 |
| [x gh readme](/ja/mod/gh/readme.md) | readme をダウンロード |
| [x gh codeurl](/ja/mod/gh/codeurl.md) | GitHub のソース URL を取得する |
| [x gh anyrun](/ja/mod/gh/anyrun.md) | GitHub Actions によるサーバーレスなスクリプト実行 |
| [x gh package](/ja/mod/gh/package.md) | GitHub Packages 管理 |
| [x gh secret](/ja/mod/gh/secret.md) | GitHub Secret 管理 |
| [x gh user](/ja/mod/gh/user.md) | ユーザー管理 |
| [x gh org](/ja/mod/gh/org.md) | 組織管理 |
| [x gh team](/ja/mod/gh/team.md) | チーム管理 |
| [x gh ddgo](/ja/mod/gh/ddgo.md) | DuckDuckGo を使って GitHub 関連情報を検索する |
| [x gh ddgoai](/ja/mod/gh/ddgoai.md) | DuckDuckGo と AI モジュールを使って GitHub 関連情報を検索して要約する |
| [x gh browse](/ja/mod/gh/browse.md) | GitHub のソースをウェブブラウザで開く |
| [x gh avatar](/ja/mod/gh/avatar.md) | ユーザーアドレス帳管理 |
| [x gh init](/ja/mod/gh/init.md) | 対話モードで設定を初期化する |
| [x gh wf](/ja/mod/gh/wf.md) | `x gh action workflow` の短縮エイリアス |
| [x gh run](/ja/mod/gh/run.md) | `x gh action run` の短縮エイリアス |
| [x gh art](/ja/mod/gh/art.md) | `x gh action artifact` の短縮エイリアス |
| [x gh notification](/ja/mod/gh/notification.md) | 通知管理 |
| [x gh cl](/ja/mod/gh/cl.md) | `x gh repo clone` の短縮エイリアス |
| [x gh search](/ja/mod/gh/search.md) | リポジトリとトピックを検索する |
