---
url: /ja/mod/cve/info.md
---
# x cve info

id で 1 件以上の CVE レコードを検索（年ごとの軽量キャッシュ、快速フィールドのみ）

## 使用例

1 件の CVE を調べる

```sh
x cve info --yml CVE-2024-0001
```

複数の CVE をまとめて調べる。年のファイルは並列でダウンロードされる

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

生の TSV として出力する（パイプに向いている）

```sh
x cve info --tsv CVE-2024-0001
```

## 使用方法

```sh
x cve info
```