---
url: /ja/mod/nets/view.md
---
# x nets view

指定したテーブルの詳細情報を表示します。対話式選択またはテーブル名の直接指定に対応しています

## 使用例

対話モードを開始して表示する表を選択する

```sh
x nets view
```

'internet' テーブルの情報（TCP/UDP 接続）を表示する

```sh
x nets view internet
```

'route' テーブルの情報を TSV 形式で出力する

```sh
x nets view --tsv route
```

## 使用方法

```sh
x nets view|v <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | テーブル名 |
