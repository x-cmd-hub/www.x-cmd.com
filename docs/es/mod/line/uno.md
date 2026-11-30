---
url: /es/mod/line/uno.md
---
# x line uno

Encontrar e imprimir las líneas únicas de la entrada estándar, conservando el orden de su primera aparición.

## Ejemplos

Procesar dos listas de números y una línea adicional, mostrar solo las líneas que aparecen una vez.

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

Mostrar los comandos que aparecen una sola vez solo en /bin o en /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line uno
```

## Uso

```sh
x line uno
```