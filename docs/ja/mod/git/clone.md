---
url: /ja/mod/git/clone.md
---
# x git clone

全オプション対応の完全クローン。クローン後に自動で gitconfig を適用します


::: tip `clone` は全機能対応のクローンコマンドで、`git clone` のすべてのオプションに対応します。
クローン後に自動的にディレクトリへ移動し、`x git config apply` を実行します。

さまざまな URL ショートカットに対応しています:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → デフォルトの所有者で自動補完
:::


## 使用方法

```sh
x git clone <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリのパスまたは URL（:gh/:gt/:gl ショートカットに対応） |
| `#2` | ディレクトリ |
