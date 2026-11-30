---
url: /es/mod/dbnomics/dataset.md
---
# x dbnomics dataset

Consultar conjuntos de datos

## Ejemplos

Ejemplo: listar todos los conjuntos de datos del BCE

```sh
x dbnomics dataset ECB
```

Ejemplo: limitar a 20 conjuntos de datos

```sh
x dbnomics dataset --limit 20 ECB
```

Ejemplo: obtener los detalles del conjunto de datos ECB/CIS

```sh
x dbnomics dataset ECB CIS
```

## Uso

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Código de proveedor |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--limit` | Número de elementos a devolver |
| `--offset` | Número de elementos a omitir |
