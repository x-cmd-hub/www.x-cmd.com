---
url: /ja/mod/abox/restart.md
---
# x abox restart

指定した abox コンテナを再起動する


::: tip
コンテナ名を指定しない場合は、既定で "abox-0" という名前のコンテナを再起動します。
:::


## 使用例

デフォルトのコンテナ abox-0 を再起動する

```sh
x abox restart
```

mybox という名前のコンテナを再起動する

```sh
x abox restart mybox
```

## 使用方法

```sh
x abox restart <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ名（省略可、既定は abox-0） |
