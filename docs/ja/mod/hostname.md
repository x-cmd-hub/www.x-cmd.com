---
url: /ja/mod/hostname.md
---
# x hostname

システムのホスト名を表示または設定します

## 使用例

例: 完全なホスト名を表示

```sh
x hostname
```

例: 短いホスト名を表示

```sh
x hostname --short
```

例: ホスト名を設定

```sh
x hostname set myhost
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hostname get](/ja/mod/hostname/get.md) | システムのホスト名を取得します（デフォルトは --long） |
| [x hostname set](/ja/mod/hostname/set.md) | システムのホスト名を設定します（sudo が必要） |
