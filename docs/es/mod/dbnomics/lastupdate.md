---
url: /es/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

Listar conjuntos de datos y proveedores actualizados recientemente

## Ejemplos

Ejemplo: listar las últimas actualizaciones

```sh
x dbnomics lastupdate
```

Ejemplo: limitar a 50 conjuntos de datos

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Uso

```sh
x dbnomics lastupdate [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--datasets-limit` | Número de conjuntos de datos a devolver (máx. 100) |
| `--datasets-offset` | Número de conjuntos de datos a omitir |
| `--providers-limit` | Número de proveedores a devolver (máx. 100) |
| `--providers-offset` | Número de proveedores a omitir |
