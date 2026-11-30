---
url: /ja/mod/cwe/info.md
---
# x cwe info

ID で 1 件以上の CWE レコードを検索する（完全な説明、関連する脆弱性、緩和策、影響など）

## 使用例

CWE-79 (XSS) の完全なレコードを YAML ブロックとして出力する

```sh
x cwe info CWE-79
```

素の id 形式（`CWE-` プレフィックスは省略可）

```sh
x cwe info 79
```

1 回の呼び出しで複数の CWE id を検索する

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

id ごとに 1 行の JSON を出力する

```sh
x cwe info CWE-79 --json
```

正規の id のみを出力する（パイプ処理向き）

```sh
x cwe info CWE-79 --raw
```

## 使用方法

```sh
x cwe info
```