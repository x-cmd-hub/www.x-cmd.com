---
url: /ja/mod/theme/ls.md
---
# x theme ls

すべてのテーマを一覧表示する

## 使用例

すべての現在の環境的主题情報を一覧表示する

```sh
x theme ls --info
```

すべてのテーマの最新バージョンを一覧表示する (最新のテーマリソースをダウンロードして使用します。リソースはデフォルトで 1 日間キャッシュされます)

```sh
x theme ls --all --no-cache
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x theme ls --all](#x-theme-ls-all) | すべてのテーマを一覧表示する |
| [x theme ls --info](#x-theme-ls-info) | すべての現在の環境的主题情報を一覧表示する（デフォルトオプション） |


### x theme ls --all

すべてのテーマを一覧表示する


- **使用方法**:

```sh
x theme ls --all|-a|all
```

### x theme ls --info

すべての現在の環境的主题情報を一覧表示する（デフォルトオプション）


- **使用方法**:

```sh
x theme ls --info|-i|info
```