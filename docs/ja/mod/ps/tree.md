---
url: /ja/mod/ps/tree.md
---
# x ps tree

BFS 走査を使ってプロセツリーを表示する。

複数の出力形式に対応し、stdout に基づいて自動判別できる。

## 使用例

例: PID 1 のプロセスツリーを表示する（既定は TSV 出力）

```sh
x ps tree 1
```

例: CSV 形式で出力する

```sh
x ps tree 1 --csv
```

例: 子プロセスの PID のみを出力する

```sh
x ps tree 1 --pidlist
```

例: 逆順出力（葉から根へ）

```sh
x ps tree 1 --reverse
```

例: 対話型 UI で表示する

```sh
x ps tree 1 --app
```

## 使用方法

```sh
x ps tree <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | ツリー走査のルート PID（デフォルト：1） |
