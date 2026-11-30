---
url: /ja/mod/abox/resume.md
---
# x abox resume

指定した abox コンテナを再開する


::: tip 一時停止中のコンテナを再開し、そのプロセスを実行し続けます。
コンテナ名を指定しない場合は、既定で "abox-0" という名前のコンテナを再開します。
:::


## 使用例

デフォルトのコンテナを再開する

```sh
x abox resume
```

mybox という名前のコンテナを再開する

```sh
x abox resume mybox
```

## 使用方法

```sh
x abox resume <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ名（省略可、既定は abox-0） |
