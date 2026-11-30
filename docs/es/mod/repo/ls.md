---
url: /es/mod/repo/ls.md
---
# x repo ls

Listar todos los repositorios de código clonados

## Uso

```sh
x repo ls [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--raw` | Salida de rutas sin procesar (provider/org/repo) |
| `--tsv` | Salida en formato de tabla TSV (provider, owner, name, filepath) |
| `--csv` | Salida en formato de tabla CSV |
| `--app` | Navegador interactivo de la aplicación csv |
| `--auto` | Modo automático (TTY→app, tubería→tsv) |
