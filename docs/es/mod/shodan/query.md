---
url: /es/mod/shodan/query.md
---
# x shodan query

Búsqueda de consulta

## Ejemplos

Listar las condiciones de consulta de búsqueda disponibles

```sh
x shodan query ls
```

Listar las etiquetas más populares

```sh
x shodan query tag
```

Buscar consultas relacionadas con 80

```sh
x shodan query search 80
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | Listar las condiciones de consulta de búsqueda disponibles |
| [x shodan query search](#x-shodan-query-search) | Buscar en el directorio de consultas de búsqueda guardadas |
| [x shodan query tag](#x-shodan-query-tag) | Listar las etiquetas más populares |


### x shodan query ls

Listar las condiciones de consulta de búsqueda disponibles


- **Uso**:

```sh
x shodan query ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | emitir datos JSON en bruto |
| `--csv` | emitir datos CSV en bruto |
| `--app` | Mostrar datos con una IU interactiva |


### x shodan query search

Buscar en el directorio de consultas de búsqueda guardadas


- **Uso**:

```sh
x shodan query search [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | emitir datos JSON en bruto |
| `--csv` | emitir datos CSV en bruto |
| `--app` | Mostrar datos con una IU interactiva |


### x shodan query tag

Listar las etiquetas más populares


- **Uso**:

```sh
x shodan query tag [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | emitir datos JSON en bruto |
| `--csv` | emitir datos CSV en bruto |
| `--app` | Mostrar datos con una IU interactiva |
