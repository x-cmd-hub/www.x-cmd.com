---
url: /ja/mod/man.md
---
# x man

man ページを対話的に閲覧・検索できる拡張版 man コマンド。tldr クイックリファレンスとコマンドラインの説明も提供します

## 使用例

例: fzf を使ってすべての man ページを対話的に閲覧する

```sh
x man
```

例: ssh コマンドの man ページを表示する

```sh
x man ssh
```

例: ssh の tldr クイックリファレンスを表示する

```sh
x man :ssh
```

例: 'disk' を含む man ページを検索する

```sh
x man -k disk
```

例: fzf を使って man ページを一覧表示して選択する

```sh
x man --fzf
```

例: mankier を使って tar コマンドのオプションを説明する

```sh
x man --explain "tar -czvf"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x man -k](/ja/mod/man/-k.md) | man ページ内でキーワードを検索する |
| [x man --explain](/ja/mod/man/--explain.md) | mankier を使ってコマンドを説明する |
| [x man --fzf](/ja/mod/man/--fzf.md) | fzf を使って現在のシステムのすべての man ページを一覧する |
