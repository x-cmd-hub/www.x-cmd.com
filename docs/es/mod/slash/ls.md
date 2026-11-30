---
url: /es/mod/slash/ls.md
---
# x slash ls

Listar todos los slash commands registrados

## Ejemplos

Listar todos los slash commands

```sh
x slash ls
```

Salida en formato TSV

```sh
x slash ls --tsv
```

Mostrar solo los nombres de los comandos

```sh
x slash ls --word
```

## Uso

```sh
x slash ls [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tsv` | Salida en formato TSV |
| `--app` | Usar la interfaz de aplicación interactiva |
| `--word` | Mostrar solo los nombres de los comandos |
| `--advise` | Mostrar en formato name:desc para la finalización de comandos |
