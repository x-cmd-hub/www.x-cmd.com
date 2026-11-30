---
url: /ja/mod/proxy.md
---
# x proxy

プロキシを設定するためのツール

## 使用例

プロキシ関連のすべての環境変数を 127.0.0.1:7070 に設定する

```sh
x proxy set 127.0.0.1:7070
```

シェル環境内のすべてのプロキシ設定を解除する

```sh
x proxy unset
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x proxy set](/ja/mod/proxy/set.md) | シェル環境にプロキシを設定します。パラメータがない場合は現在の設定（http_proxy、https_proxy など）を表示します |
| [x proxy unset](/ja/mod/proxy/unset.md) | シェル環境内のすべてのプロキシ設定を解除する |
| [x proxy ls](/ja/mod/proxy/ls.md) | プロキシ関連のすべての環境変数を表示する |
