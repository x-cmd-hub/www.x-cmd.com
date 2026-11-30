---
url: /ja/mod/ls.md
---
# x ls

ファイル情報とシステム情報をよりわかりやすく表示する ls コマンドの改良版

## 使用例

例: 対話型 app でフォルダとファイルを表示する

```sh
x ls :app
```

例: CPU 情報を表示する

```sh
x ls :cpu
```

例: メモリ情報を表示する

```sh
x ls :mem
```

例: プロセス情報を表示する

```sh
x ls :proc
```

例: PATH 情報を表示する

```sh
x ls :path
```

## 使用方法

```sh
x ls [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | ファイルパス |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ls :cpu](/ja/mod/ls/:cpu.md) | CPU 情報を表示する |
| [x ls :mem](/ja/mod/ls/:mem.md) | 仮想メモリ情報を表示する |
| [x ls :proc](/ja/mod/ls/:proc.md) | プロセス情報を表示する |
| [x ls :path](/ja/mod/ls/:path.md) | PATH 情報を表示する |
| [x ls :app](/ja/mod/ls/:app.md) | app でフォルダとファイルを表示する |
