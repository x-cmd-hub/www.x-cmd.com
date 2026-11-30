---
url: /ja/mod/git/cl.md
---
# x git cl

軽量クローン、LFS の大きなファイルをスキップ (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` は `clone` の軽量版で、GIT_LFS_SKIP_SMUDGE=1 を設定して LFS ファイルの取得をスキップします。
大容量ファイルなしでリポジトリのコードを素早く確認するのに向いています。

LFS ファイルを含む完全なクローンには `clone` を使ってください。
:::


## 使用例

例: GitHub リポジトリを軽量クローン、LFS をスキップ

```sh
x git cl :gh/x-cmd/x-cmd
```

## 使用方法

```sh
x git cl <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリのパスまたは URL（:gh/:gt/:gl ショートカットに対応） |
| `#2` | ディレクトリ |
