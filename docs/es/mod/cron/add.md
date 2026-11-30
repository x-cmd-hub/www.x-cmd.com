---
url: /es/mod/cron/add.md
---
# x cron add

Añadir una tarea cron


::: tip
¿No estás seguro de que tu expresión cron es correcta? Pruébala primero con x cron match
:::


## Uso

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Expresión de tiempo cron (min hora día mes día de la semana) |
| `#2` | Comando a ejecutar |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres (predeterminado DEFAULT) |
| `--name` |  | Especificar el nombre de la tarea (debe ser único) |
| `--desc` |  | Descripción de la tarea |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--once` | Ejecutar solo una vez, eliminar automáticamente tras la ejecución |
