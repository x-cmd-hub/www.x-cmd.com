---
url: /es/mod/cve/year.md
---
# x cve year

Explorar los CVE publicados en un año concreto

## Ejemplos

Transmitir todos los CVE publicados en 2024 (TSV sin formato)

```sh
x cve year --tsv 2024
```

Solo los CVE con puntuación CVSS ≥ 9

```sh
x cve year --tsv 2024 --score 9
```

Filtrar las filas cuyo cve / ghsa / desc contenga 'chromium' (sin distinguir mayúsculas de minúsculas)

```sh
x cve year --tsv 2024 --grep chromium
```

Transmitir tres años a la vez

```sh
x cve year --tsv 2023 2024 2025
```

## Uso

```sh
x cve year
```