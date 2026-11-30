---
url: /mod/cve/year.md
---
# x cve year

Browse CVEs published in a given year

## Examples

Stream every CVE published in 2024 (raw TSV)

```sh
x cve year --tsv 2024
```

Only CVEs with CVSS score ≥ 9

```sh
x cve year --tsv 2024 --score 9
```

Filter rows whose cve / ghsa / desc contains 'chromium' (case-insensitive)

```sh
x cve year --tsv 2024 --grep chromium
```

Stream three years at once

```sh
x cve year --tsv 2023 2024 2025
```

## Usage

```sh
x cve year
```