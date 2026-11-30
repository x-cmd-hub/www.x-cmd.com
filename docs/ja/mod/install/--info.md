---
url: /ja/mod/install/--info.md
---
# x install --info

ソフトウェアのインストール手順とプロジェクトカードをまとめて表示する


::: tip `x install --printinfo` の後に `x install --report` を実行するのと同じです。上半分はローカルのインストール手順、
下半分は x-cmd-install-stat から取得したプロジェクトカードです。
:::


## 使用例

jq のインストール方法とプロジェクトカードを表示する

```sh
x install --info jq
```

## 使用方法

```sh
x install --info <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 問い合わせるソフトウェア名 |
