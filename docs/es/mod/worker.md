---
url: /es/mod/worker.md
---
# x worker

Gestor de procesos worker en segundo plano con inicio, parada, consulta, comprobación de vida y listado.

Aísla los workers por espacio de nombres y nombre, y usa la huella del proceso para verificar si siguen vivos.


::: tip Comparación de tres: worker = proceso persistente en segundo plano (p. ej. demonio); bgjob = tarea única en segundo plano; cron = tarea programada recurrente.
Consulte x bgjob --help para una comparación completa.
:::


## Ejemplos

Ejemplo: iniciar un worker en segundo plano llamado mytask

```sh
x worker run --name mytask -- my_command arg1
```

Ejemplo: detener el worker en segundo plano llamado mytask

```sh
x worker stop --name mytask
```

Ejemplo: comprobar si el worker está vivo

```sh
x worker isalive --name mytask
```

Ejemplo: mostrar la información del worker (PID, hora de inicio, estado)

```sh
x worker info --name mytask
```

Ejemplo: listar todos los workers

```sh
x worker ls
```

Ejemplo: iniciar un worker en un espacio de nombres personalizado

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x worker run](/es/mod/worker/run.md) | Iniciar un proceso worker en segundo plano |
| [x worker stop](/es/mod/worker/stop.md) | Detener el proceso worker especificado y eliminar su archivo de estado |
| [x worker isalive](/es/mod/worker/isalive.md) | Comprobar si el proceso worker especificado sigue en ejecución |
| [x worker info](/es/mod/worker/info.md) | Mostrar los detalles del worker |
| [x worker ls](/es/mod/worker/ls.md) | Listar todos los workers |
