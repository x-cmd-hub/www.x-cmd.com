---
url: /de/mod/cve/year.md
---
# x cve year

Im vergebenen Jahr veröffentlichte CVEs durchsuchen

## Beispiele

Alle 2024 veröffentlichten CVEs streamen (rohes TSV)

```sh
x cve year --tsv 2024
```

Nur CVEs mit CVSS-Score ≥ 9

```sh
x cve year --tsv 2024 --score 9
```

Zeilen filtern, deren cve / ghsa / desc 'chromium' enthält (ohne Beachtung der Groß-/Kleinschreibung)

```sh
x cve year --tsv 2024 --grep chromium
```

Drei Jahre gleichzeitig streamen

```sh
x cve year --tsv 2023 2024 2025
```

## Verwendung

```sh
x cve year
```