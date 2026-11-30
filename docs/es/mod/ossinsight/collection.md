---
url: /es/mod/ossinsight/collection.md
---
# x ossinsight collection

Obtener datos de colecciones

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ossinsight collection ls](#x-ossinsight-collection-ls) | Listar todas las colecciones |
| [x ossinsight collection hot](#x-ossinsight-collection-hot) | Listar colecciones populares |
| [x ossinsight collection ranking](#x-ossinsight-collection-ranking) | Obtener ranking de repositorios de una colección |
| [x ossinsight collection repos](#x-ossinsight-collection-repos) | Listar repositorios de una colección |


### x ossinsight collection ls

Listar todas las colecciones


- **Ejemplos**:

Listar todas las colecciones (tabla interactiva por defecto)

```sh
x ossinsight collection ls
```

Listar colecciones en formato CSV

```sh
x ossinsight collection ls --csv
```

Listar colecciones en formato TSV

```sh
x ossinsight collection ls --tsv
```

Listar colecciones en formato JSON

```sh
x ossinsight collection ls --json
```

Listar colecciones en formato YAML

```sh
x ossinsight collection ls --yml
```

- **Uso**:

```sh
x ossinsight collection ls
```

### x ossinsight collection hot

Listar colecciones populares


- **Ejemplos**:

Listar colecciones populares (tabla interactiva por defecto)

```sh
x ossinsight collection hot
```

Listar colecciones populares en formato CSV

```sh
x ossinsight collection hot --csv
```

Listar colecciones populares en formato JSON

```sh
x ossinsight collection hot --json
```

- **Uso**:

```sh
x ossinsight collection hot
```

### x ossinsight collection ranking

Obtener ranking de repositorios de una colección


- **Ejemplos**:

Obtener ranking de la colección por estrellas

```sh
x ossinsight collection ranking <collection-id> --type stars
```

Obtener ranking de la colección por issues

```sh
x ossinsight collection ranking <collection-id> --type issues
```

Obtener ranking de la colección por PR

```sh
x ossinsight collection ranking <collection-id> --type prs
```

Obtener ranking para el periodo de 90 días

```sh
x ossinsight collection ranking <collection-id> --period 90d
```

- **Uso**:

```sh
x ossinsight collection ranking
```

### x ossinsight collection repos

Listar repositorios de una colección


- **Ejemplos**:

Obtener repositorios de una colección

```sh
x ossinsight collection repos <collection-id>
```

Obtener la segunda página de repositorios

```sh
x ossinsight collection repos <collection-id> --page 2
```

50 elementos por página

```sh
x ossinsight collection repos <collection-id> --page-size 50
```

- **Uso**:

```sh
x ossinsight collection repos
```