---
url: /pt-pt/mod/cve/detail.md
---
# x cve detail

Obter o registro upstream COMPLETO do CVEProject/cvelistV5 (produtos afetados, CWE, referências, métricas, cronologia, ADP)

## Exemplos

Obter o registro upstream completo — bloco yml: metadados, descrições, produtos afetados, CWE, CVSS, referências, linha do tempo, ADP

```sh
x cve detail --yml CVE-2024-0001
```

Transmitir o JSON bruto do upstream

```sh
x cve detail --json CVE-2024-0001
```

Uma linha TSV por par de produto/versão afetado (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

Obter vários registros em uma única chamada

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## Utilização

```sh
x cve detail
```