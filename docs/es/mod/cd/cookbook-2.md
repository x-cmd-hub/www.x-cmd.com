---
url: /es/mod/cd/cookbook-2.md
---

# x cd (2) - Retroceso por directorios

## Búsqueda interactiva de directorios padre

El comando `c ...` es un alias del comando `c -b`. Tras ejecutar el comando `c ...`, **x-cmd** ofrece una app interactiva que te permite buscar todos los directorios padre y saltar a ellos.

```sh
c ...
```

![c ...](/es/image/mod/cd.2_1.webp)

En el comando `cd`, `..` suele representar el directorio padre. Por eso, **x-cmd** usa `...` para representar todos los directorios padre.


## Retroceder a los directorios padre que coinciden con una palabra clave

Ejecutar el comando `c .../[keyword]` hace que la app interactiva abierta muestre solo los directorios padre relacionados con la palabra clave.

Por ejemplo, para que la app interactiva abierta muestre solo los directorios padre cuyo camino contenga la cadena "src":

```sh
c .../src        # Equivalente al comando `c -b src`
```

![c .../src](/es/image/mod/cd.2_2.webp)
