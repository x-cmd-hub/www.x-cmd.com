---
url: /ja/mod/bakman/backup.md
---
# x bakman backup

ファイルにタイムスタンプ付きバックアップを作成

## 使用例

例: 単一ファイルをバックアップ

```sh
x bakman backup /path/to/config.json
```

例: 複数の設定ファイルをまとめてバックアップ

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## 使用方法

```sh
x bakman backup <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | バックアップするファイルパス（複数可） |
