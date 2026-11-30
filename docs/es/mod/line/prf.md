---
url: /es/mod/line/prf.md
---
# x line prf

Formatea e imprime cada línea de la entrada estándar usando una cadena de formato al estilo printf.

## Ejemplos

Añade el prefijo "item_" a cada línea.

```sh
seq 3 | x line prf "item_%s\n"
```

Formatea cada línea con un patrón personalizado.

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## Uso

```sh
x line prf
```