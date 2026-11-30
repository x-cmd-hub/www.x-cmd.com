---
url: /ja/mod/tmux/theme.md
---
# x tmux theme

tmux のテーマを管理 (ls / use / unuse / current / --app)

## 使用方法

```sh
x tmux theme [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--app` | 対話的なテーマ選択 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tmux theme ls](#x-tmux-theme-ls) | 利用可能なテーマを一覧 |
| [x tmux theme use](#x-tmux-theme-use) | テーマを切り替える |
| [x tmux theme unuse](#x-tmux-theme-unuse) | 既定のテーマに戻す |
| [x tmux theme current](#x-tmux-theme-current) | 現在のテーマを表示 |


### x tmux theme ls

利用可能なテーマを一覧


- **使用方法**:

```sh
x tmux theme ls
```

### x tmux theme use

テーマを切り替える


- **使用方法**:

```sh
x tmux theme use
```

### x tmux theme unuse

既定のテーマに戻す


- **使用方法**:

```sh
x tmux theme unuse
```

### x tmux theme current

現在のテーマを表示


- **使用方法**:

```sh
x tmux theme current
```