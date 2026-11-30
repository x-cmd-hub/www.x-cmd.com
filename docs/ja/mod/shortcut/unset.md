---
url: /ja/mod/shortcut/unset.md
---
# x shortcut unset

ショートカットを削除する

## 使用例

mac という名前のショートカットを削除する

```sh
x shortcut unset mac
```

darwin システム上の m のショートカットを削除する

```sh
x shortcut unset --platform darwin m
```

x-cmd フィールドが mac であるすべてのショートカットを削除する

```sh
x shortcut unset --by x-cmd mac
```

`ls -lah` を指すすべてのショートカットを削除する

```sh
x shortcut unset --by cmd 'ls -lah'
```

openai カテゴリ内のすべてのショートカットを削除する

```sh
x shortcut unset --by category openai
```

## 使用方法

```sh
x shortcut unset [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--platform` |  | 指定したプラットフォームのショートカット設定のみ削除する |
| `--by` |  | 指定したフィールドで検索して削除する |
