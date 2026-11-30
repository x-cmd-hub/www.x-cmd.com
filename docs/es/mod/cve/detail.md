---
url: /es/mod/cve/detail.md
---
# x cve detail

Obtener el registro upstream COMPLETO de CVEProject/cvelistV5 (productos afectados, CWE, referencias, métricas, cronología, ADP)

## Ejemplos

Obtener el registro upstream completo: bloque yml con metadatos, descripciones, productos afectados, CWE, CVSS, referencias, cronología y ADP

```sh
x cve detail --yml CVE-2024-0001
```

Transmitir el JSON sin procesar de origen

```sh
x cve detail --json CVE-2024-0001
```

Una fila TSV por cada par de producto/versión afectado (id / state / vendor / product / version / cwe / score / vector / desc)

```sh
x cve detail --tsv CVE-2024-0001
```

Obtener varios registros en una sola llamada

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## Uso

```sh
x cve detail
```