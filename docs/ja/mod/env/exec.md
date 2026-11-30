---
url: /ja/mod/env/exec.md
---
# x env exec

指定した pkg アプリケーションで実行ファイルを実行する

## 使用例

node v18.12.0 を使用して helloworld.js ファイルを実行する

```sh
x env exec node=v18.12.0 -- node helloworld.js
```

## 使用方法

```sh
x env exec <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 実行ファイルへのパス |
