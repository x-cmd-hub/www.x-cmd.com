---
url: /es/mod/ps.md
---
# x ps

Visor de estado de procesos PS para mostrar información sobre los procesos en ejecución.

Admite visualización interactiva, varios formatos de salida (CSV, JSON, TSV) y más.

## Ejemplos

Ejemplo: Ver procesos con la aplicación csv interactiva

```sh
x ps
```

Ejemplo: Ver procesos de forma interactiva usando fzf

```sh
x ps fz
```

Ejemplo: Obtener el tiempo de inicio del proceso actual

```sh
x ps stime
```

Ejemplo: Obtener el tiempo de inicio del PID 1234

```sh
x ps stime 1234
```

Ejemplo: Salida en formato CSV

```sh
x ps --csv
```

Ejemplo: Convertir datos de ps a formato JSON

```sh
ps -ef | x ps --tojson
```

Ejemplo: Salida de información de procesos en formato JSON

```sh
x ps --json
```

Ejemplo: Convertir la salida de ps aux a CSV

```sh
ps aux | x ps --tocsv
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ps fz](/es/mod/ps/fz.md) | Ver procesos de forma interactiva usando fzf |
| [x ps stime](/es/mod/ps/stime.md) | Obtener la hora de inicio del proceso como marca de tiempo |
| [x ps tree](/es/mod/ps/tree.md) | Mostrar el árbol de procesos mediante recorrido BFS.

Admite varios formatos de salida y puede detectarse automáticamente según stdout. |
| [x ps monitor](/es/mod/ps/monitor.md) | Consulta el uso de CPU/memoria de un único PID una vez por segundo y emite un resumen YAML con min/max/avg de cpu, rss_kb, threads y (en Linux) children. El número de muestras por defecto es 5; pasa -c 0 para ejecutar de forma continua hasta Ctrl-C o que salga el PID. |
| [x ps --tocsv](/es/mod/ps/--tocsv.md) | Convertir datos de ps a formato CSV |
| [x ps --tojson](/es/mod/ps/--tojson.md) | Convertir datos de ps a formato JSON |
