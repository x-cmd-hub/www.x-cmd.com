---
url: /es/mod/eget/ls.md
---
# x eget ls

Sin argumentos, listar todos los paquetes instalables con eget desde la base de datos de x install; con un repo, listar sus releases o los artefactos de un release concreto


::: tip Llamar a `x eget ls` sin argumentos filtra el TSV de x install buscando filas cuya columna rule contenga `/eget`, y emite un TSV de 3 columnas: NAME / REPO / DESCRIPTION.
La lista es grande (~800 entradas) y compatible con tuberías: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## Ejemplos

Listar todos los paquetes instalables con eget (desde x install)

```sh
x eget ls
```

Filtrar por palabra clave

```sh
x eget ls | grep ripgrep
```

Listar todos los releases de un repo

```sh
x eget ls BurntSushi/ripgrep
```

Listar los artefactos de un release concreto

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

Listar releases de GitLab

```sh
x eget ls gl:owner/repo
```

## Uso

```sh
x eget ls [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Repositorio (user/repo o nombre corto gh:/gl:/cb:) |
| `#2` | Etiqueta del release (omítala para listar todos los releases) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--forge` | Especificar forge |
| `--limit` | Máximo de releases a listar (por defecto 20) |
| `--no-ccmd` | Omitir la caché y forzar una petición fresca a la API |
