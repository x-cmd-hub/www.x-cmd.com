---
url: /ja/mod/webtop/run.md
---
# x webtop run

webtop イメージから新しいコンテナを作成して実行する

## 使用例

webtop イメージから ubuntu-kde デスクトップシステムのコンテナを作成する

```sh
x webtop container run ubuntu-kde
```

ubuntu-kde コンテナを作成し、コンテナの後缀として 007 を設定する

```sh
x webtop container run --name 007 ubuntu-kde
```

ubuntu-kde コンテナを作成し、ポート 40001 を使用するよう設定する

```sh
x webtop container run -p 40001 ubuntu-kde
```

## 使用方法

```sh
x webtop run <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | webtop イメージ |
