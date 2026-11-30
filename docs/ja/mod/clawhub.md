---
url: /ja/mod/clawhub.md
---
# x clawhub

ClawHub は OpenClaw チームが提供するスキルマーケットプレイスで、厳選された高品質なスキルパッケージを取りそろえています。

clawhub モジュールは ClawHub プラットフォーム API に対する x-cmd の軽量な CLI ラッパーで、スキルの検索・表示・ダウンロード・公開・管理ができます。


::: tip 中国のユーザーは、デフォルトで火上引擎が提供するミラーサイト (cn.clawhub-mirror.com)  통해高速アクセスできます。
ミラーには同期の遅延が発生することがあり、新規公開されたスキルは一時的に利用できない場合があります。

メインサイトに戻るには `x clawhub --cfg endpoint="https://clawhub.ai"` を実行してください。
:::

::: tip
公開など認証が必要な機能を使うには、先に `x clawhub login` を実行してトークンを設定してください
:::

::: tip
ClawHub API - https://clawhub.ai/api/v1/openapi.json
:::


## 使用例

最新のスキル一覧を見る

```sh
x clawhub explore
```

人気のスキル Top 10 を表示

```sh
x clawhub explore --sort trending --limit 10
```

http を含むスキルを検索

```sh
x clawhub search "http"
```

スキルの詳細を表示

```sh
x clawhub skill get ontology
```

スキルのパッケージをファイルにダウンロード

```sh
x clawhub download ontology -o ./ontology.zip
```

トークンでログイン

```sh
x clawhub login clh_xxxx
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x clawhub --cfg](/ja/mod/clawhub/--cfg.md) | 設定項目の管理（閲覧/設定/削除） |
| [x clawhub --cur](/ja/mod/clawhub/--cur.md) | 現在有効な設定値を表示する |
| [x clawhub login](/ja/mod/clawhub/login.md) | ClawHub アカウントにログインする |
| [x clawhub logout](/ja/mod/clawhub/logout.md) | ClawHub アカウントからログアウトする |
| [x clawhub whoami](/ja/mod/clawhub/whoami.md) | 現在ログイン中のアカウント情報を表示する |
| [x clawhub account](/ja/mod/clawhub/account.md) | アカウント管理（whoami/login/logout） |
| [x clawhub explore](/ja/mod/clawhub/explore.md) | 最新のスキル一覧を見る |
| [x clawhub search](/ja/mod/clawhub/search.md) | ClawHub スキルマーケットを検索する |
| [x clawhub skill](/ja/mod/clawhub/skill.md) | スキル管理（検索/取得/公開/削除/移行） |
| [x clawhub download](/ja/mod/clawhub/download.md) | スキルパッケージをダウンロードする |
| [x clawhub check](/ja/mod/clawhub/check.md) | 公開前の問題を調べるためにローカルスキルディレクトリをチェックする |
| [x clawhub preview](/ja/mod/clawhub/preview.md) | /tmp にスキル公開のプレビューを作成する |
| [x clawhub publish](/ja/mod/clawhub/publish.md) | 完全な公開ワークフロー（check -&gt; preview -&gt; upload） |
