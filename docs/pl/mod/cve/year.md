---
url: /pl/mod/cve/year.md
---
# x cve year

Przeglądaj CVE opublikowane w danym roku

## Przykłady

Strumuj wszystkie CVE opublikowane w 2024 roku (surowe TSV)

```sh
x cve year --tsv 2024
```

Tylko CVE z oceną CVSS ≥ 9

```sh
x cve year --tsv 2024 --score 9
```

Filtruj wiersze, których cve / ghsa / desc zawiera 'chromium' (bez rozróżniania wielkości liter)

```sh
x cve year --tsv 2024 --grep chromium
```

Strumuj trzy lata naraz

```sh
x cve year --tsv 2023 2024 2025
```

## Użycie

```sh
x cve year
```