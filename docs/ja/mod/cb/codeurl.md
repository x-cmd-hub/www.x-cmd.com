---
url: /ja/mod/cb/codeurl.md
---
# x cb codeurl

Codeberg のソース URL を取得する

## 使用例

x-cmd/x-cmd リポジトリのデフォルトブランチにある README.md の生のファイル URL を取得する

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

x-cmd/x-cmd リポジトリの X ブランチにある LICENSE/LICENSE.txt の生のファイル URL を取得する

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## 使用方法

```sh
x cb codeurl <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | https://codeberg.org で始まるリソースアドレス |
