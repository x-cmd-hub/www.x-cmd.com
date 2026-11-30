---
url: /ja/mod/tmp/root.md
---
# x tmp root

一時ルートの管理（デフォルトは get）

## 使用方法

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | サブコマンド（get, get_, set）<br>`get` &#124; `get_` &#124; `set` |
| `#2` | パス（set サブコマンドでのみ必要） |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | 現在の一時ルートディレクトリを取得する |
| [x tmp root set](#x-tmp-root-set) | 一時ルートディレクトリを設定する |


### x tmp root get

現在の一時ルートディレクトリを取得する


- **使用方法**:

```sh
x tmp root get
```

### x tmp root set

一時ルートディレクトリを設定する


- **使用方法**:

```sh
x tmp root set <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 新しい一時ルートディレクトリのパス |
