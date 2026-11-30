---
url: /ja/mod/umami.md
---
# x umami

umami の CLI


::: tip Umami Cloud のアクセストークンの入手: https://umami.is/docs/cloud/api-key
- 対話環境では `x umami init` で設定を初期化します。設定はローカルに保存されます。
- `x umami --cfg token=<token>` を実行してアクセストークンを追加します。
- V2 API エンドポイント: https://api.umami.is (クラウド) または http://&lt;self-hosted&gt;/api (セルフホスト v2)
:::


## 使用例

すべてのウェブサイトを一覧表示（デフォルトは対話テーブル）

```sh
x umami site ls
```

ウェブサイトを CSV 形式で一覧表示

```sh
x umami site ls --csv
```

ウェブサイトを TSV 形式で一覧表示

```sh
x umami site ls --tsv
```

ウェブサイトを JSON 形式で一覧表示

```sh
x umami site ls --json
```

ウェブサイトを YAML 形式で一覧表示

```sh
x umami site ls --yml
```

ウェブサイトを作成する

```sh
x umami site create mysite example.com
```

ウェブサイトの統計を取得

```sh
x umami site stat x-cmd
```

ウェブサイトの統計を JSON で取得

```sh
x umami site stat x-cmd --json
```

ページビュー数を取得

```sh
x umami site pv x-cmd
```

日別のページビュー数を取得

```sh
x umami site pv x-cmd --unit day
```

現在のアクティブユーザーを取得

```sh
x umami site active x-cmd
```

URL の統計を取得

```sh
x umami site metric x-cmd --type url
```

国別の分布を取得

```sh
x umami site metric x-cmd --type country
```

ブラウザの統計を取得

```sh
x umami site metric x-cmd --type browser
```

OS の統計を取得

```sh
x umami site metric x-cmd --type os
```

デバイスの統計を取得

```sh
x umami site metric x-cmd --type device
```

リファラーの統計を取得

```sh
x umami site metric x-cmd --type referrer
```

ウェブサイトのイベントを取得

```sh
x umami site event x-cmd
```

ウェブサイトをリセット（すべてのデータを削除）

```sh
x umami site reset x-cmd
```

イベントデータを取得

```sh
x umami event ls x-cmd
```

イベントフィールド統計を取得

```sh
x umami event field x-cmd
```

イベント統計のサマリーを取得

```sh
x umami event stat x-cmd
```

セッション統計を取得

```sh
x umami session stat x-cmd
```

現在のユーザー情報を取得

```sh
x umami me ls --me
```

ユーザーのチームを取得

```sh
x umami me ls --teams
```

ユーザーのウェブサイトを取得

```sh
x umami me ls --websites
```

トークンとエンドポイントを設定する

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

現在の設定を表示する

```sh
x umami --cur
```

対話式の初期化設定

```sh
x umami init
```

チーム配下にウェブサイトを作成する

```sh
x umami site create mysite example.com --teamId <team-id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami cfg](/ja/mod/umami/cfg.md) | umami モジュールの設定を管理する |
| [x umami cur](/ja/mod/umami/cur.md) | 現在のセッションを管理するための Umami モジュール設定 |
| [x umami init](/ja/mod/umami/init.md) | 対話式でフォームから設定を初期化する |
| [x umami site](/ja/mod/umami/site.md) | ウェブサイトの管理とトラッキング |
| [x umami event](/ja/mod/umami/event.md) | イベントデータを取得 |
| [x umami me](/ja/mod/umami/me.md) | 現在のユーザー情報、チーム、ウェブサイトを取得 |
| [x umami session](/ja/mod/umami/session.md) | セッション関連の操作 |
