---
url: /es/mod/stat.md
---
# x stat

Muestra información del estado de archivos o sistemas de archivos.

Muestra metadatos detallados como permisos, propietario, tamaño,

marcas de tiempo y otros atributos del archivo.

## Ejemplos

Ejemplo: Ver los detalles de todos los archivos de la ruta actual mediante la TUI

```sh
x stat
```

Ejemplo: Ver el estado detallado de file.txt

```sh
x stat file.txt
```

Ejemplo: Mostrar el estado del sistema de archivos del directorio raíz

```sh
x stat -f /
```

Ejemplo: Mostrar el estado del archivo en formato JSON

```sh
x stat -j file.txt
```

Ejemplo: Iniciar la interfaz interactiva para explorar el estado de los archivos

```sh
x stat --app
```

## Uso

```sh
x stat <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | archivo |
