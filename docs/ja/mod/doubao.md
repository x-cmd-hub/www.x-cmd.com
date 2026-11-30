---
url: /ja/mod/doubao.md
---
# x doubao

Volcano Ark プラットフォーム経由で Doubao 大規模言語モデルにアクセス


::: tip
- 公式サイト: https://www.volcengine.com/product/doubao
- Doubao API キーの取得: https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey
- 対話環境では `x doubao init` を使って初期化設定を行います。設定はローカルに保存されます。
- `x doubao --cfg apikey=<apikey>` コマンドを実行すると、アクセスキーを追加できます。
:::


## 使用例

Doubao 大規模言語モデルのテスト

```sh
@doubao "What is the history of the Great Wall?"
```

Doubao の doubao-seed-1-8-251228 モデルのテスト

```sh
@doubao --model doubao-seed-1-8-251228 "How many Rs are there in the word strawberry?"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x doubao init](/ja/mod/doubao/init.md) | 対話モードで設定を初期化する |
| [x doubao --cfg](/ja/mod/doubao/--cfg.md) | apikey や model などの設定項目を管理します |
| [x doubao --cur](/ja/mod/doubao/--cur.md) | 現在のセッションの既定値の管理 |
