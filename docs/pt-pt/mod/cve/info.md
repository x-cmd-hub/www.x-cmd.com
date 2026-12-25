---
url: /pt-pt/mod/cve/info.md
---
# x cve info

Consultar um ou mais registos CVE por id (cache por ano enxuta; apenas campos rápidos)

## Exemplos

Consultar uma única CVE

```sh
x cve info --yml CVE-2024-0001
```

Consultar várias CVEs de uma vez; os ficheiros por ano são descarregados em paralelo

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

Saída como TSV em bruto (bom para pipes)

```sh
x cve info --tsv CVE-2024-0001
```

## Utilização

```sh
x cve info
```