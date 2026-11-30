---
url: /ja/mod/gddy.md
---
# x gddy

ターミナルコマンドで Godaddy ウェブサイトを管理


::: tip Godaddy の API キーとシークレットキーを取得: https://developer.godaddy.com/keys
- 対話環境では `x gddy init` で設定を初期化できます。設定はローカルに保存されます。
- `x gddy --cfg key=<key> secret=<secret>` を実行してアクセストークンを追加することもできます。
- - 本番環境のキーとシークレットを設定してください
- x gddy &lt;subcmd&gt;、subcmd が有効なサブコマンドでない場合、subcmd はドメイン名として扱われ、x がその使用可否を確認します
:::


## 使用例

現在のアカウント下のすべてのドメインを一覧表示

```sh
x gddy domain ls
```

ドメイン google.com が購入可能かどうかを確認

```sh
x gddy search google.com
```

指定したドメイン x-net.org に、名前が "hjj" でデータが "114.34.18.48" の DNS レコードを追加

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

指定したドメイン x-net.org から名前が "hjj" の DNS レコードを削除

```sh
x gddy domain record rm --name hjj  x-net.org
```

指定したドメイン x-net.org から名前が "hjj" の DNS レコードを削除します

```sh
x gddy domain info x-net.org
```
## はじめに



gddy モジュールは X-CMD による Godaddy API のまとめで、posix shell、awk、curl を使って実装しています。



## 機能の概要



gddy モジュールは主として、日常的に最もよく使うドメイン情報の検索と、ドメインの DNS 設定の追加・削除・変更を用意しています。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gddy domain](/ja/mod/gddy/domain.md) | ドメイン管理 |
| [x gddy search](/ja/mod/gddy/search.md) | 指定したドメインが使用可能かどうかを確認 (この API を利用するにはアカウント下に 20 個以上のドメインが必要) |
| [x gddy init](/ja/mod/gddy/init.md) | 設定を初期化 |
| [x gddy --cfg](/ja/mod/gddy/--cfg.md) | godaddy の設定管理 |
