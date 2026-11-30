---
url: /ja/mod/eget/usels.md
---
# x eget usels

use でインストールしたすべての記録（owner/repo とバイナリ名）を一覧表示する。ヘッダー付き TSV

## 使用例

すべてのインストール記録を一覧表示する

```sh
x eget usels
```

インストール数を数える（ヘッダーをスキップ）

```sh
x eget usels | tail -n +2 | wc -l
```

特定のレポジトリに絞り込む

```sh
x eget usels | grep ripgrep
```

## 使用方法

```sh
x eget usels
```