---
url: /ja/mod/moonshot.md
---
# x moonshot

Moonshot が提供する AI サービスを利用する。Moonshot の大規模言語モデルは Kimi と呼ばれている


::: tip
- Moonshot の API キーを取得: https://platform.moonshot.cn/console/api-keys
- 対話環境では `x moonshot init` で設定を初期化できます。設定はローカルに保存されます。
- `x moonshot --cfg apikey=<apikey>` を実行してアクセスキーを追加することもできます。
:::


## 使用例

ファイルの内容を中国語に翻訳する

```sh
x moonshot chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

ファイルの内容を中国語に翻訳する（エイリアスを使用）

```sh
@kimi --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

消費したトークン数を計算する

```sh
x moonshot chat request --count --file ./abstract.cn.md "Translate to chinese"
```

すべてのモデルを一覧表示する

```sh
x moonshot model ls
```
## はじめに



Moonshot モジュールは、Moonshot のモデル Kimi のコマンドラインツールで、x-cmd が駆動し、主に posix shell、awk、curl を使って実装しています。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x moonshot init](/ja/mod/moonshot/init.md) | 対話モードで設定を初期化する |
| [x moonshot --cur](/ja/mod/moonshot/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x moonshot --cfg](/ja/mod/moonshot/--cfg.md) | apikey などの設定項目を管理する |
| [x moonshot chat](/ja/mod/moonshot/chat.md) | moonshot と対話する |
| [x moonshot file](/ja/mod/moonshot/file.md) | ファイル管理 |
| [x moonshot balance](/ja/mod/moonshot/balance.md) | アカウント残高照会 |
| [x moonshot model](/ja/mod/moonshot/model.md) | モデルの閲覧と管理 |
