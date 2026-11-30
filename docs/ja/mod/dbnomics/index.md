---
url: /ja/mod/dbnomics/index.md
---
# x dbnomics index

ローカルデータセットインデックスの生成と照会

## 使用例

例: リモートから完全なデータセットインデックスをダウンロード

```sh
x dbnomics index generate
```

例: インデックス済みの全データセットを一覧表示

```sh
x dbnomics index ls
```

例: GDP を含むデータセットを検索

```sh
x dbnomics index ls GDP
```

例: grep で Eurostat データセットを絞り込む

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## 使用方法

```sh
x dbnomics index
```