---
url: /es/mod/line/contain.md
---
# x line contain

Comprobar si un archivo o la entrada estándar contiene la cadena objetivo, devuelve 0 si se encuentra.

## Ejemplos

Comprobar si el archivo contiene "pattern" e imprimir "found" si es así.

```sh
x line contain pattern /path/to/file && echo "found"
```

## Uso

```sh
x line contain
```