---
url: /es/mod/path.md
---
# x path

Herramienta de línea de comandos para gestionar la variable PATH

## Ejemplos

Ejemplo: usar la aplicación interactiva para ver los directorios de PATH

```sh
x path
```

Ejemplo: añadir un directorio al principio de PATH

```sh
x path unshift /usr/bin
```

Ejemplo: añadir un directorio al final de PATH

```sh
x path push /usr/local/bin
```

Ejemplo: eliminar los directorios duplicados de PATH

```sh
x path uniq
```

Ejemplo: eliminar el directorio /bin de PATH

```sh
x path rm /bin
```

Ejemplo: eliminar el último directorio de PATH

```sh
x path pop
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x path ls](/es/mod/path/ls.md) | Listar los directorios de archivos introducidos por la variable PATH |
| [x path unshift](/es/mod/path/unshift.md) | Añadir un nuevo directorio al principio de la variable PATH |
| [x path push](/es/mod/path/push.md) | Añadir un nuevo directorio de archivos al final de la variable PATH |
| [x path uniq](/es/mod/path/uniq.md) | Eliminar los directorios duplicados en la variable PATH |
| [x path pop](/es/mod/path/pop.md) | Eliminar el último directorio de la variable PATH |
| [x path rm](/es/mod/path/rm.md) | Eliminar el directorio de archivos introducido por la variable PATH |
