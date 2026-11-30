---
url: /es/mod/dbnomics/series.md
---
# x dbnomics series

Consultar series temporales

## Ejemplos

Ejemplo: listar todas las series del conjunto de datos ECB/CIS

```sh
x dbnomics series ECB CIS
```

Ejemplo: incluir observaciones

```sh
x dbnomics series --observations ECB CIS
```

Ejemplo: obtener las observaciones de una serie concreta

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## Uso

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Código de proveedor |
| `#2` | Código del conjunto de datos |
| `#3` | Código de la serie (opcional) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--observations` | Devolver observaciones |
| `--facets` | Devolver facetas de dimensiones |
| `--no-metadata` | No devolver metadatos |
| `--format` | Formato de salida (json, csv) |
| `--align-periods` | Alinear los periodos entre todas las series |
| `--dimensions` | Objeto de filtro de dimensiones en JSON |
| `--q` | Consulta de búsqueda de texto completo |
| `--limit` | Número de elementos a devolver (máx. 1000) |
| `--offset` | Número de elementos a omitir |
