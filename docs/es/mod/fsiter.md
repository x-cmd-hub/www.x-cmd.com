---
url: /es/mod/fsiter.md
---
# x fsiter

Itera y busca archivos/directorios con opciones de filtrado flexibles.

Admite recorrido en profundidad, filtrado de archivos/carpetas y gestión de archivos ocultos.

Proporciona tanto listado interactivo como funciones de consulta compatibles con scripts.



El comportamiento por defecto (sin subcomando) lista los elementos no ocultos del directorio actual.


::: tip Opciones de filtrado para --ls:
--file: Mostrar solo archivos

--folder: Mostrar solo directorios

--hidden: Incluir archivos ocultos (que comienzan por .)

--hidden-only: Mostrar solo archivos ocultos



Estas opciones se pueden combinar: --file --hidden muestra todos los archivos incluidos los ocultos.



Para scripts, usa funciones internas como --file_, --dir1_, etc.
:::


## Ejemplos

Ejemplo: Listar todos los elementos no ocultos del directorio actual

```sh
x fsiter
```

Ejemplo: Listar elementos del directorio /tmp

```sh
x fsiter /tmp
```

Ejemplo: Listar explícitamente el contenido del directorio

```sh
x fsiter --ls /home
```

Ejemplo: Listar solo archivos (excluir directorios)

```sh
x fsiter --ls --file
```

Ejemplo: Listar solo directorios

```sh
x fsiter --ls --folder
```

Ejemplo: Listar todos los elementos incluidos los archivos ocultos

```sh
x fsiter --ls --hidden
```

Ejemplo: Listar solo archivos y directorios ocultos

```sh
x fsiter --ls --hidden-only
```

Ejemplo: Listar todos los archivos incluidos los ocultos

```sh
x fsiter --ls --file --hidden
```

Ejemplo: Listar todos los directorios de /var incluidos los ocultos

```sh
x fsiter --ls --folder --hidden /var
```

Ejemplo: Recorrido DFS de /home/user, imprimir cada elemento (solo hijos directos)

```sh
x fsiter --dfs /home/user 0 0 echo
```

Ejemplo: DFS con límite de profundidad (maxdepth=2, actual + 2 niveles)

```sh
x fsiter --dfs /home/user 0 2 echo
```

Ejemplo: Contar el número de elementos en /var/log

```sh
x fsiter --filecount /var/log
```

Ejemplo: Comprobar si el directorio está vacío

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

Ejemplo: Comprobar si existe un archivo que coincide con el patrón en el directorio actual

```sh
x fsiter --exist .bashrc && echo "Found"
```

Ejemplo: Contar todos los archivos (incluidos los ocultos) en /etc

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

Ejemplo: DFS con límite de profundidad 1, mostrar el contenido de los archivos (directorio actual + subdirectorios)

```sh
x fsiter --dfs . 0 1 cat
```

Ejemplo: Listar archivos de configuración ocultos con límite

```sh
x fsiter --ls --hidden ~/.config | head -20
```

Ejemplo: Contar los ejecutables en /usr/bin

```sh
x fsiter --filecount /usr/bin
```

Ejemplo: Comprobar y procesar los archivos que coinciden con el patrón

```sh
x fsiter --exist config && cat config*
```

Ejemplo: Listar los archivos de registro con detalles

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

Ejemplo: Calcular el MD5 de todos los archivos fuente

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

Ejemplo: Obtener información de archivos con límite de profundidad (maxdepth=2)

```sh
x fsiter --dfs /home 0 2 stat
```

Ejemplo: Eliminar el directorio solo si está vacío

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

Ejemplo: Contar los directorios ocultos

```sh
x fsiter --ls --folder --hidden | wc -l
```

Ejemplo: Guardar el número de archivos en un archivo

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

Ejemplo: Listar todos los archivos .sh del directorio actual

```sh
x fsiter --glob . "*.sh"
```

Ejemplo: Listar todos los archivos .conf en /etc

```sh
x fsiter --glob /etc "*.conf"
```

Ejemplo: Listar todos los archivos .c y .h

```sh
x fsiter --glob . "*.[ch]"
```

Ejemplo: Listar elementos que empiezan por test_ en el directorio src

```sh
x fsiter --glob src "test_*"
```

Ejemplo: Eliminar todos los archivos .log usando una coincidencia glob

```sh
x fsiter --glob . "*.log" | xargs rm
```

Ejemplo: Listar el contenido de cron/default/ (la / final solo coincide con directorios)

```sh
x fsiter --glob . "cron/default/"
```

Ejemplo: Glob de varios niveles: buscar crontab.tsv en cualquier subdirectorio de job

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

Ejemplo: Glob de varios niveles: buscar crontab.tsv a dos niveles de profundidad en cualquier ruta

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fsiter --ls](/es/mod/fsiter/--ls.md) | Listar el contenido del directorio con opciones de filtrado (predeterminado si no hay subcomando) |
| [x fsiter --dfs](/es/mod/fsiter/--dfs.md) | Recorrido en profundidad del árbol de directorios |
| [x fsiter --filecount](/es/mod/fsiter/--filecount.md) | Contar el número de elementos de un directorio |
| [x fsiter --dirempty](/es/mod/fsiter/--dirempty.md) | Comprobar si el directorio está vacío (devuelve 0 si lo está, 1 si no) |
| [x fsiter --exist](/es/mod/fsiter/--exist.md) | Comprobar si existe en el directorio actual un archivo o directorio que coincida con el patrón |
| [x fsiter --count_](/es/mod/fsiter/--count_.md) | Devolver la cantidad de archivos coincidentes mediante la variable x_ (busca *pattern* en el directorio actual) |
| [x fsiter --glob](/es/mod/fsiter/--glob.md) | Listar los elementos que coinciden con un patrón glob en el directorio especificado |
| [x fsiter --file_](/es/mod/fsiter/--file_.md) | [Script] Obtener todos los archivos (separados por saltos de línea, vía x_) |
| [x fsiter --file1_](/es/mod/fsiter/--file1_.md) | [Script] Obtener solo el primer archivo (vía x_) |
| [x fsiter --file01_](/es/mod/fsiter/--file01_.md) | [Script] Obtener el archivo solo si existe exactamente uno (vía x_) |
| [x fsiter --dir_](/es/mod/fsiter/--dir_.md) | [Script] Obtener todos los directorios (separados por saltos de línea, vía x_) |
| [x fsiter --dir1_](/es/mod/fsiter/--dir1_.md) | [Script] Obtener solo el primer directorio (vía x_) |
| [x fsiter --dir01_](/es/mod/fsiter/--dir01_.md) | [Script] Obtener el directorio solo si existe exactamente uno (vía x_) |
