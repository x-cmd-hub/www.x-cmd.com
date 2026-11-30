---
url: /mod/cve/info.md
---
# x cve info

Look up one or more CVE records by id (slim per-year cache; quick fields only)

## Examples

Look up a single CVE

```sh
x cve info --yml CVE-2024-0001
```

Look up several CVEs at once; year files are downloaded in parallel

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

Output as raw TSV (good for piping)

```sh
x cve info --tsv CVE-2024-0001
```

## Usage

```sh
x cve info
```