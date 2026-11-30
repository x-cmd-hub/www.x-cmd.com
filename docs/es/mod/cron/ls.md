---
url: /es/mod/cron/ls.md
---
# x cron ls

Listar todas las tareas del espacio de nombres actual (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
Salida TSV, apta para tuberías; combínela con x cron ls &#124; grep para filtrar tareas
:::


## Uso

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres (predeterminado DEFAULT) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tsv` | Salida en formato TSV |
| `--auto` | Detectar automáticamente el formato de salida |
