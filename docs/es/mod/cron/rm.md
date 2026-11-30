---
url: /es/mod/cron/rm.md
---
# x cron rm

Eliminar una tarea por nombre


::: tip
¿Quieres confirmar antes de eliminar? Comprueba primero con x cron ls
:::


## Uso

```sh
x cron rm [OPTIONS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la tarea (sintaxis posicional antigua, se prefiere --name) |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres (predeterminado DEFAULT) |
| `--name` |  | Nombre de la tarea |
