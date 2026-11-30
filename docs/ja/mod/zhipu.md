---
url: /ja/mod/zhipu.md
---
# x zhipu

Zhipu AI モデルを使用


::: tip
- 智譜公式サイト: https://bigmodel.cn
- Zhipu API キーの取得: https://bigmodel.cn/usercenter/proj-mgmt/apikeys
- 対話環境では `x zhipu init` で設定を初期化できます。設定はローカルに保存されます。
- コマンド `x zhipu --cfg apikey=<apikey>` を実行してアクセス apikey を追加します。
:::


## 使用例

Zhipu AI モデルでテスト

```sh
@glm "What is the history of the Great Wall?"
@glm --model glm-4.7 "How many Rs are there in the word strawberry?"'

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x zhipu init](/ja/mod/zhipu/init.md) | 対話モードで設定を初期化する |
| [x zhipu --cfg](/ja/mod/zhipu/--cfg.md) | apikey や model などの設定項目を管理 |
| [x zhipu --cur](/ja/mod/zhipu/--cur.md) | 現在のセッションの既定値の管理 |
