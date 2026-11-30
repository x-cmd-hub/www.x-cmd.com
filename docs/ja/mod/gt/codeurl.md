---
url: /ja/mod/gt/codeurl.md
---
# x gt codeurl

Gitee のソース URL を取得する

## 使用例

x-cmd/x-cmd リポジトリのデフォルトブランチにある README.md の生のファイル URL を取得する

```sh
x gt codeurl https://gitee.com/x-cmd/x-cmd
```

x-cmd/x-cmd リポジトリの X ブランチにある LICENSE/LICENSE.txt の生のファイル URL を取得する

```sh
x gt codeurl https://gitee.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

## 使用方法

```sh
x gt codeurl <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | https://codeberg.org で始まるリソースのアドレス |
