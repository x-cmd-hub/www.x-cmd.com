---
url: /ja/mod/gl/codeurl.md
---
# x gl codeurl

GitLab のソース URL を取得

## 使用例

x-cmd/x-cmd リポジトリのデフォルトブランチにある README.md の raw ファイル URL を取得

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd
```

x-cmd/x-cmd リポジトリの X ブランチにある LICENSE/LICENSE.txt の raw ファイル URL を取得

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## 使用方法

```sh
x gl codeurl <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | https://gitlab.com で始まるリソースのアドレス |
