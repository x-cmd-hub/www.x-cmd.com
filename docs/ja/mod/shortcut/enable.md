---
url: /ja/mod/shortcut/enable.md
---
# x shortcut enable

ショートカットを有効にする

## 使用例

mac という名前のショートカットを有効にする

```sh
x shortcut enable mac
```

darwin システム上の m のショートカットを有効にする

```sh
x shortcut enable --platform darwin m
```

x-cmd フィールドが mac であるすべてのショートカットを有効にする

```sh
x shortcut enable --by x-cmd mac
```

openai カテゴリ内のすべてのショートカットを有効にする

```sh
x shortcut enable --by category openai
```

## 使用方法

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--platform` |  | 指定したプラットフォームのショートカットのみ有効にする |
| `--by` |  | 指定したフィールドで一括有効にする |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | ショートカットを有効にして設定する（見つからない場合は set を実行） |


### x shortcut enable --set

ショートカットを有効にして設定する（見つからない場合は set を実行）


- **使用方法**:

```sh
x shortcut enable --set
```