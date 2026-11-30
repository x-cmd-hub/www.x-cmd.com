---
url: /ja/mod/abox/tmux.md
---
# x abox tmux

tmux 経由でコンテナに接続する


::: tip コンテナ内で tmux セッションを開始します。長時間実行する対話型タスクに適しています。
コンテナ名を指定しない場合は、既定で "abox-0" という名前のコンテナに接続します。
:::


## 使用例

tmux 経由でデフォルトのコンテナに接続する

```sh
x abox tmux
```

tmux 経由で mybox という名前のコンテナに接続する（短縮形）

```sh
x abox t mybox
```

tmux 経由で mybox という名前のコンテナに接続し、claude という名前の tmux セッションを開始する

```sh
x abox t mybox:claude
```

## 使用方法

```sh
x abox tmux|t <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ名（省略可、既定は abox-0） |
