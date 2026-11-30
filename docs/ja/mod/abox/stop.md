---
url: /ja/mod/abox/stop.md
---
# x abox stop

指定した abox コンテナを停止する


::: tip
コンテナ名を指定しない場合は、既定で "abox-0" という名前のコンテナを停止します。
:::


## 使用例

デフォルトのコンテナ abox-0 を停止する

```sh
x abox stop
```

mybox という名前のコンテナを停止する

```sh
x abox stop mybox
```

## 使用方法

```sh
x abox stop <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ名（省略可、既定は abox-0） |
