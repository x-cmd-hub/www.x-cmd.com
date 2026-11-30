---
url: /ja/mod/mistral.md
---
# x mistral

Mistral が提供する AI サービスを利用する


::: tip
- mistral の API キーの取得: mistral: https://console.mistral.ai/api-keys/
- 対話環境では `x mistral init` で設定を初期化できます。設定はローカルに保存されます。
- コマンド `x mistral --cfg apikey=<apikey>` を実行して API キーを追加します。
:::


## 使用例

ファイルの内容を中国語に翻訳する

```sh
x mistral chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

ファイルの内容を中国語に翻訳する（エイリアスを使用）

```sh
@mistral --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

すべてのモデルを一覧表示する

```sh
x mistral model ls
```
## はじめに



Mistral モジュールは、Mistral の大規模モデル向けのコマンドラインクライアントで、x-cmd が駆動し、主に posix shell、awk、curl を使って実装しています。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mistral init](/ja/mod/mistral/init.md) | 対話モードで設定を初期化する |
| [x mistral --cur](/ja/mod/mistral/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x mistral --cfg](/ja/mod/mistral/--cfg.md) | apikey などの設定項目を管理します |
| [x mistral chat](/ja/mod/mistral/chat.md) | mistral と対話する |
| [x mistral model](/ja/mod/mistral/model.md) | モデルの表示と管理 |
