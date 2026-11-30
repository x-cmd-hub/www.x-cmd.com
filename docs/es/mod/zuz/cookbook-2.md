---
url: /es/mod/zuz/cookbook-2.md
---

# x zuz (2) - Descomprime archivos de varios formatos sin esfuerzo

## Descomprimir archivos en el directorio actual

`x uz` es la forma abreviada del comando `x zuz decompress`, que descomprime archivos en el directorio actual o en un directorio que indiques. Te permite descomprimir archivos sin preocuparte por el formato concreto ni por la herramienta de extracción.

Por ejemplo, para descomprimir un archivo `zip` y extraer su contenido en el directorio actual:

```sh
x uz gh_2.67.0_windows_amd64.zip
```

<!-- [image] Salida del comando x uz al descomprimir en el directorio actual -->
![x uz 1](/es/image/mod/zuz.2_1.webp)

Sea cual sea el formato del archivo, `x uz` elige automáticamente el método de descompresión adecuado según la extensión del archivo.

## Descomprimir archivos en un directorio concreto

`x uz` permite descomprimir archivos en un directorio concreto; solo tienes que indicar la ruta del directorio de destino.

Por ejemplo, para descomprimir un archivo `zip` y extraer su contenido en el directorio `./gh`:

```sh
x uz gh_2.67.0_windows_amd64.zip ./gh
```

<!-- [image] Salida del comando x uz al descomprimir en un directorio concreto -->
![x uz 2](/es/image/mod/zuz.2_2.webp)

Si el directorio `./gh` no existe, `x uz` lo crea automáticamente, de modo que los archivos se extraigan correctamente en la ubicación indicada.

## Descomprimir archivos y borrar el archivo comprimido después

En algunos casos te puede interesar borrar automáticamente el archivo comprimido después de descomprimirlo, para ahorrar espacio en disco. El comando `x uzr` (forma abreviada de `x zuz uzr`) te ayuda a lograrlo.

Por ejemplo, para descomprimir un archivo `zip` y borrarlo automáticamente después:

```sh
x uzr gh_2.67.0_windows_amd64.zip
```

<!-- [image] Salida del comando x uzr -->
![x uzr](/es/image/mod/zuz.2_3.webp)

Esto es especialmente útil cuando manejas muchos archivos comprimidos temporales o tareas automatizadas, sobre todo con archivos grandes o descompresiones frecuentes, ya que ahorra espacio de almacenamiento de forma efectiva.

---
[Más] Para más información sobre el módulo zuz, visita el sitio web oficial de x-cmd - x-cmd.com/mod/zuz
