---
url: /ja/mod/eget/unuse.md
---
# x eget unuse

use でインストールしたバイナリを削除する

## 使用例

rg を削除する

```sh
x eget unuse rg
```

owner/repo で削除する

```sh
x eget unuse BurntSushi/ripgrep
```

すべて削除する

```sh
x eget unuse --all
```

## 使用方法

```sh
x eget unuse [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--all` | use でインストールしたすべてのバイナリを削除する |
