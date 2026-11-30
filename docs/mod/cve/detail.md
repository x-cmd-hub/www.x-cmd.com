---
url: /mod/cve/detail.md
---
# x cve detail

Fetch the FULL upstream record from CVEProject/cvelistV5 (affected products, CWE, references, metrics, timeline, ADP)

## Examples

Fetch the full upstream record — yml block: metadata, descriptions, affected, CWE, CVSS, references, timeline, ADP

```sh
x cve detail --yml CVE-2024-0001
```

Stream the raw upstream JSON

```sh
x cve detail --json CVE-2024-0001
```

One TSV row per affected product/version pair (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

Fetch multiple records in one call

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## Usage

```sh
x cve detail
```