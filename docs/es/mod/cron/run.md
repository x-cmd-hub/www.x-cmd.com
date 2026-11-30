---
url: /es/mod/cron/run.md
---
# x cron run

Ejecutar el demonio cron en primer plano (bucle, comprueba y ejecuta las tareas coincidentes cada minuto)


::: tip
Para depurar, el primer plano muestra la salida en tiempo real; para producción use x cron service start
:::


## Uso

```sh
x cron run [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--ns` |  | Especificar el espacio de nombres (predeterminado DEFAULT) |
| `--fp` |  | Especificar la ruta del directorio de la lista de tareas |
