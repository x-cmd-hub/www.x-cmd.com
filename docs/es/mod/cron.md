---
url: /es/mod/cron.md
---
# x cron

Planificador de tareas cron ligero con add, remove, list y pruebas de coincidencia.

Las tareas se aíslan por espacio de nombres con soporte de zona horaria por espacio de nombres.

Admite el formato de tiempo cron estándar (min hour day month dow).

Cada tarea se guarda como un directorio que contiene el patrón cron, el script cmd

y una descripción opcional.


::: tip Comparación de los tres: cron = tarea programada recurrente (misión cron con múltiples tareas); bgjob = tarea única en segundo plano; worker = proceso en segundo plano persistente (por ejemplo, un demonio).
Consulte x bgjob --help para la comparación completa.
:::


## Ejemplos

Ejemplo: Añadir una tarea con descripción que se ejecuta cada 5 minutos

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

Ejemplo: Añadir una tarea de una sola vez

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

Ejemplo: Listar todas las tareas

```sh
x cron ls
```

Ejemplo: Eliminar una tarea

```sh
x cron rm myjob
```

Ejemplo: Comprobar si la hora actual coincide con un patrón cron

```sh
x cron match "*/5 * * * *"
```

Ejemplo: Comprobar si una hora concreta coincide con un patrón cron

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

Ejemplo: Establecer la zona horaria de programación del espacio de nombres actual

```sh
x cron tz Asia/Shanghai
```

Ejemplo: Iniciar el demonio cron

```sh
x cron service start
```

Ejemplo: Depurar en primer plano el demonio de un espacio de nombres

```sh
x cron run --ns mynamespace
```

Ejemplo: Disparar manualmente la ejecución de una tarea única

```sh
x cron runonce
```

Ejemplo: Ejecutar una tarea concreta directamente para probarla

```sh
x cron exec myjob
```

Ejemplo: Ver los detalles de la última ejecución de una tarea

```sh
x cron history myjob
```

Ejemplo: Ver los detalles de ejecución de una marca de tiempo concreta

```sh
x cron history myjob 1715673705
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cron add](/es/mod/cron/add.md) | Añadir una tarea cron |
| [x cron rm](/es/mod/cron/rm.md) | Eliminar una tarea por nombre |
| [x cron ls](/es/mod/cron/ls.md) | Listar todas las tareas del espacio de nombres actual (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd) |
| [x cron match](/es/mod/cron/match.md) | Comprobar si una hora coincide con un patrón cron (usa la hora actual por defecto) |
| [x cron tz](/es/mod/cron/tz.md) | Configurar la zona horaria de programación de tareas |
| [x cron run](/es/mod/cron/run.md) | Ejecutar el demonio cron en primer plano (bucle, comprueba y ejecuta las tareas coincidentes cada minuto) |
| [x cron runonce](/es/mod/cron/runonce.md) | Ejecutar una vez todas las tareas que coinciden con la hora actual (sin bucle) |
| [x cron history](/es/mod/cron/history.md) | Ver los detalles de ejecución de una tarea cron (muestra la última si se omite la marca de tiempo) |
| [x cron exec](/es/mod/cron/exec.md) | Ejecutar directamente el comando de una tarea concreta (ignorando la coincidencia de tiempo de cron, para probarla) |
| [x cron service](/es/mod/cron/service.md) | Gestionar el demonio cron |
