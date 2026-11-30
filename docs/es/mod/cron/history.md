---
url: /es/mod/cron/history.md
---
# x cron history

Ver los detalles de ejecución de una tarea cron (muestra la última si se omite la marca de tiempo)

## Uso

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la tarea |
| `#2` | Marca de tiempo de ejecución (unix epoch), omítala para mostrar la más reciente |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres (predeterminado DEFAULT) |
