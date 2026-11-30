---
url: /ja/mod/grok.md
---
# x grok

xAI grok モデルを使う


::: tip
- xAI API キーの取得: https://console.x.ai/team/default/api-keys
- 対話環境では `x grok init` で設定を初期化できます。設定はローカルに保存されます。
- `x grok --cfg apikey=<apikey>` を実行してアクセスキーを追加することもできます
- このモジュールはまだ公開実験段階です。問題があれば issue でお知らせください。
:::


## 使用例

xAI grok モデルの使用テスト

```sh
@grok "What is the history of the Great Wall?"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x grok init](/ja/mod/grok/init.md) | 対話モードで設定を初期化する |
| [x grok --cfg](/ja/mod/grok/--cfg.md) | apikey やモデルなどの設定項目を管理 |
| [x grok --cur](/ja/mod/grok/--cur.md) | 現在のセッションのデフォルト値の管理 |
| [x grok model](/ja/mod/grok/model.md) | モデルの表示と管理 |
