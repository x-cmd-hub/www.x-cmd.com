---
url: /ja/mod/shortcut/rename.md
---
# x shortcut rename

ショートカットの名前を変更する

## 使用例

ショートカット m を mcli に変更する

```sh
x shortcut rename m mcli
```

darwin システム上でショートカット m を mcli に変更する

```sh
x shortcut rename --platform darwin m mcli
```

## 使用方法

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 元のショートカット名 |
| `#2` | 新しいショートカット名 |


## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--platform` |  | 指定したプラットフォームのショートカットのみ名前を変更する |
