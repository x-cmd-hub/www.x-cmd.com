---
url: /ja/mod/epoch/now.md
---
# x epoch now

タイムスタンプが現在から一定期間内か確認する（--le と/または --ge の指定が必須）


::: tip
cron が-running 中路gementすぎる？ スクリプトで `x epoch now --le 1m $(cat ts.txt)` とすれば 1 分以内でなければ終了コード 1 になります
:::

::: tip
整数 epoch は秒精度、少数あり epoch（例: 1710000000.123）は自動的にミリ秒精度を使い、is もそれを検出します
:::


## 使用例

例: タイムスタンプが 5 分以内か確認（typical なトークン期限切れチェック）

```sh
x epoch now --le 5m 1710000000
```

例: タイムスタンプの経過時間が 10 分〜1 時間か確認

```sh
x epoch now --le 1h --ge 10m 1710000000
```

例: ユーザーキャッシュディレクトリのタイムスタンプに 30 日 TTL を適用

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## 使用方法

```sh
x epoch now
```