---
url: /ja/mod/pixi/unuse.md
---
# x pixi unuse

ユーザー環境でソフトウェアパッケージをアンインストールする。`x pixi use rm` または `pixi global uninstall` と同等。

## 使用例

ユーザー環境で jq をアンインストールすることは `pixi global uninstall jq` の実行と同等です

```sh
x pixi unuse jq
```

## 使用方法

```sh
x pixi unuse <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |
