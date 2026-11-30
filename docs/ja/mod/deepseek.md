---
url: /ja/mod/deepseek.md
---
# x deepseek

DeepSeek AI モデルを使用する


::: tip
- DeepSeek API キーを取得: https://platform.deepseek.com/api-keys
- 対話環境では `x deepseek init` を使って設定を初期化します。設定はローカルに保存されます。
- `x deepseek --cfg apikey=<apikey>` を実行してアクセスキーを追加します。
:::


## 使用例

DeepSeek V3 モデルの使用をテストする

```sh
@ds "What is the history of the Great Wall?"
```

DeepSeek 推論モデルの使用をテストする

```sh
@ds --model deepseek-reasoner "How many Rs are there in the word strawberry?"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x deepseek init](/ja/mod/deepseek/init.md) | 対話モードで設定を初期化する |
| [x deepseek --cfg](/ja/mod/deepseek/--cfg.md) | apikey や model などの設定項目を管理する |
| [x deepseek --cur](/ja/mod/deepseek/--cur.md) | 現在のセッションの既定値の管理 |
| [x deepseek b](/ja/mod/deepseek/b.md) | ユーザーの現在の残高を取得する |
