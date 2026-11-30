---
url: /ja/mod/gh/codeurl.md
---
# x gh codeurl

GitHub のソース URL を取得する

## 使用例

x-cmd/x-cmd リポジトリのデフォルトブランチにある README.md の raw ファイル URL を取得する

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

x-cmd/x-cmd リポジトリの X ブランチにある LICENSE/LICENSE.txt の raw ファイル URL を取得する

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

koalaman/shellcheck リポジトリの GitHub-Actions wiki 記事の raw ファイル URL を取得する

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## 使用方法

```sh
x gh codeurl <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | https://github.com で始まるリソースのアドレス |
