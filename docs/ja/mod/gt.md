---
url: /ja/mod/gt.md
---
# x gt

コマンドラインから Gitee を管理する


::: tip Gitee のアクセストークンを取得: https://gitee.com/profile/personal_access_tokens
- 対話式環境では `x gt init` で初期化できます。設定はローカルに保存されます。
- コマンド `x gt --cfg token=<token>` を実行してアクセストークンを追加します。
:::


## 使用例

現在のユーザー情報を取得する

```sh
x gt user info
```

対話式 UI で現在のユーザーのリポジトリを表示する

```sh
x gt repo ls
```

ファイルをリリースの添付ファイルとしてアップロードする

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## はじめに



gt モジュールは、x-cmd チームが Gitee API を用いて Gitee CLI モジュールを Shell と AWK でまとめたもので、Gitee のワークフローを軽量かつ効率的に管理することを目的としています。


- x-cmd のモジュール之一的 gt モジュールは、導入してすぐ使える機能と親切なコマンドライン自動補完を提供します。
- gt モジュールのコマンド設計は x-cmd CLI の原則に従うため、他の x-cmd CLI ツールとの一貫性が保たれます。
- x-cmd の TUI 仕組みを使い、一貫して扱いやすいコマンドライン操作画面を提供します。

## 使用方法

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | 現在のコマンドが使用している設定ファイルのパス |
| `--profile` &lt;name&gt; |  | 現在のコマンドが使用している設定プロファイル名 |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--cur` | 現在のセッションのデフォルト値管理 |
| `--cfg` | gt の設定管理 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo](/ja/mod/gt/repo.md) | リポジトリ管理 |
| [x gt user](/ja/mod/gt/user.md) | ユーザー管理 |
| [x gt org](/ja/mod/gt/org.md) | 組織管理 |
| [x gt enterprise](/ja/mod/gt/enterprise.md) | 企業管理 |
| [x gt issue](/ja/mod/gt/issue.md) | Issue 管理 |
| [x gt pr](/ja/mod/gt/pr.md) | Pull Request 管理 |
| [x gt notification](/ja/mod/gt/notification.md) | 通知管理 |
| [x gt codeurl](/ja/mod/gt/codeurl.md) | Gitee のソース URL を取得する |
| [x gt avatar](/ja/mod/gt/avatar.md) | ユーザーアドレス帳管理 |
| [x gt init](/ja/mod/gt/init.md) | 対話式モードで設定を初期化する |
| [x gt cl](/ja/mod/gt/cl.md) | `x gt repo clone` の短縮形 |
