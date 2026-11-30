---
url: /ja/mod/shortcut/disable.md
---
# x shortcut disable

ショートカットを無効にする

## 使用例

mac という名前のショートカットを無効にする

```sh
x shortcut disable mac
```

darwin システム上の m のショートカットを無効にする

```sh
x shortcut disable --platform darwin m
```

word フィールドが m であるすべてのショートカットを無効にする

```sh
x shortcut disable --by word m
```

x-cmd フィールドが mac であるすべてのショートカットを無効にする

```sh
x shortcut disable --by x-cmd mac
```

`ls -lah` を指すすべてのショートカットを無効にする

```sh
x shortcut disable --by cmd 'ls -lah'
```

openai カテゴリ内のすべてのショートカットを無効にする

```sh
x shortcut disable --by category openai
```

## 使用方法

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--platform` |  | 指定したプラットフォームのショートカットのみ無効にする |
| `--by` |  | 指定したフィールドで一括無効にする |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | ショートカットを無効にして設定する（見つからない場合は set を実行） |


### x shortcut disable --set

ショートカットを無効にして設定する（見つからない場合は set を実行）


- **使用方法**:

```sh
x shortcut disable --set
```