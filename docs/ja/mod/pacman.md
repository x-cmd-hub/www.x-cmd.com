---
url: /ja/mod/pacman.md
---
# x pacman

pacman のコマンドライン体験を、対話型 UI、ミラー管理、プロキシ設定で強化します

## 使用例

対話型 app でソフトウェアツールを検索してインストールする。

```sh
x pacman
```

fzf をインストールする

```sh
x pacman install fzf
```

ローカルデータを更新しシステムをアップグレードする

```sh
x pacman -Syu
```

ネイティブの pacman コマンドのヘルプを参照する

```sh
x pacman -- -h
```

## 使用方法

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `pacman` のサブコマンドまたはオプションを拡張する |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--runmain`, `--` | pacman コマンドを直接実行する |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pacman install](/ja/mod/pacman/install.md) | ソフトウェアツールをインストールする（対話環境では対話型 APP が既定で使用されます） |
| [x pacman browse](/ja/mod/pacman/browse.md) | ブラウザで pacman の Wiki を開く |
| [x pacman ls](/ja/mod/pacman/ls.md) | インストール済みソフトウェアを一覧表示する |
| [x pacman la](/ja/mod/pacman/la.md) | インストール可能なソフトウェアを一覧表示する |
| [x pacman proxy](/ja/mod/pacman/proxy.md) | pacman が現在使用しているプロキシを表示または変更する |
| [x pacman mirror](/ja/mod/pacman/mirror.md) | pacman が現在使用しているミラーを表示または変更する |
