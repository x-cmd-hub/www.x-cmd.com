---
url: /es/mod/cd/cookbook-3.md
---

# x cd (3) - Abreviaturas y exploración hacia delante

## Explorar directorios con rutas abreviadas

El comando `c` permite buscar directorios mediante rutas abreviadas y saltar a ellos.

Por ejemplo, con el comando `c /u/b`. Primero comprueba si existe el directorio `/u/b`. Si existe, cambia de directorio de inmediato; si no, puedes elegir entre crear el directorio `/u/b` o buscar directorios similares (por ejemplo, `/usr/bin`, `/Users/bun`).

```sh
c /u/b
```

Si existen varios directorios similares, **x-cmd** ofrece una app interactiva para que sigas buscando y saltes al directorio que quieras.

## Exploración hacia delante de los subdirectorios

Tras ejecutar el comando `c -f`, **x-cmd** ofrece una app interactiva que te permite buscar todos los subdirectorios y saltar a ellos.

```sh
c -f
```

Ejecutar el comando `c -f [keyword]` hace que la app interactiva abierta muestre solo los subdirectorios relacionados con la palabra clave.

Por ejemplo, para que la app interactiva abierta muestre solo los subdirectorios cuyo camino contenga la cadena "theme":

```sh
c -f theme
```
