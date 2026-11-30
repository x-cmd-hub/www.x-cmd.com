---
url: /ja/mod/cve/detail.md
---
# x cve detail

CVEProject/cvelistV5 から完全な上流レコードを取得（影響を受ける製品、CWE、参照、メトリクス、タイムライン、ADP）

## 使用例

完全な上流レコードを取得する — yml ブロック: メタデータ、説明、影響を受ける製品、CWE、CVSS、参照、タイムライン、ADP

```sh
x cve detail --yml CVE-2024-0001
```

上流の生の JSON をストリーム出力する

```sh
x cve detail --json CVE-2024-0001
```

影響を受ける製品/バージョンの組ごとに 1 行の TSV (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

1 回の呼び出しで複数のレコードを取得する

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## 使用方法

```sh
x cve detail
```