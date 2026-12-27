---
url: /pt-pt/mod/cve/info.md
---
# x cve info

Consultar um ou mais registros CVE por id (cache por ano enxuto; apenas campos rápidos)

## Exemplos

Consultar uma única CVE

```sh
x cve info --yml CVE-2024-0001
```

Consultar várias CVEs de uma vez; os arquivos por ano são baixados em paralelo

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

Saída como TSV bruto (bom para canalização)

```sh
x cve info --tsv CVE-2024-0001
```

## Utilização

```sh
x cve info
```