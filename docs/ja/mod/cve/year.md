---
url: /ja/mod/cve/year.md
---
# x cve year

指定年に公開された CVE を閲覧する

## 使用例

2024 年に公開されたすべての CVE をストリーム出力（生の TSV）

```sh
x cve year --tsv 2024
```

CVSS スコア ≥ 9 の CVE のみ

```sh
x cve year --tsv 2024 --score 9
```

cve / ghsa / desc に 'chromium' を含む行をフィルタ（大文字小文字を区別しない）

```sh
x cve year --tsv 2024 --grep chromium
```

3 年分をまとめてストリーム出力

```sh
x cve year --tsv 2023 2024 2025
```

## 使用方法

```sh
x cve year
```