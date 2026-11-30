---
url: /es/mod/cve/info.md
---
# x cve info

Buscar uno o varios registros CVE por id (capa por año reducida; solo campos rápidos)

## Ejemplos

Consultar una sola CVE

```sh
x cve info --yml CVE-2024-0001
```

Consultar varias CVE a la vez; los archivos por año se descargan en paralelo

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

Generar como TSV sin procesar (ideal para canalizar)

```sh
x cve info --tsv CVE-2024-0001
```

## Uso

```sh
x cve info
```