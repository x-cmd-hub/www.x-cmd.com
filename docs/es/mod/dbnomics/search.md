---
url: /es/mod/dbnomics/search.md
---
# x dbnomics search

Buscar conjuntos de datos por texto completo


::: tip
Los resultados de búsqueda suelen ser imprecisos. Es preferible usar la ruta provider → dataset → series para encontrar datos.
:::


## Ejemplos

Ejemplo: buscar GDP France

```sh
x dbnomics search "GDP France"
```

Ejemplo: mostrar los resultados de búsqueda en JSON para uso programático

```sh
x dbnomics search --json "unemployment"
```

## Uso

```sh
x dbnomics search [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Término de búsqueda |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--limit` | Número de elementos a devolver (máx. 100) |
| `--offset` | Número de elementos a omitir |
