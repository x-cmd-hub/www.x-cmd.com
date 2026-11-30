---
url: /ja/mod/eget/ls.md
---
# x eget ls

引数なしの場合は x install データベースから eget で導入可能なすべてのパッケージを一覧表示し、レポジトリを指定した場合はそのリリースまたは特定のリリースの成果物を一覧表示する


::: tip 引数なしで `x eget ls` を呼ぶと、x install の TSV から rule 列に `/eget` を含む行だけを絞り込み、3 列の TSV（NAME / REPO / DESCRIPTION）を出力します。
リストは約 800 件と多いのでパイプラインとの相性が最適です: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## 使用例

eget で導入可能なすべてのパッケージを一覧表示する（x install から）

```sh
x eget ls
```

キーワードで絞り込む

```sh
x eget ls | grep ripgrep
```

リポジトリのすべてのリリースを一覧表示する

```sh
x eget ls BurntSushi/ripgrep
```

特定のリリースに含まれる成果物を一覧表示する

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

GitLab のリリースを一覧表示する

```sh
x eget ls gl:owner/repo
```

## 使用方法

```sh
x eget ls [FLAGS] <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ（user/repo または短縮名 gh:/gl:/cb:） |
| `#2` | リリースタグ（省略するとすべてのリリースを一覧表示） |


## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--forge` | forge を指定する |
| `--limit` | 表示するリリースの最大数（デフォルト 20） |
| `--no-ccmd` | キャッシュをスキップして API を強制的に再リクエストする |
