---
url: /es/mod/line/uni.md
---
# x line uni

Deduplicar las líneas de la entrada estándar y mostrar solo la primera aparición. Usa un conjunto para búsqueda O(1), más rápido que `sort | uniq`.

## Ejemplos

Deduplicar dos listas de números (1, 2, 3 y 3, 2, 1) y mostrar la secuencia única 1, 2, 3.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Mostrar todos los comandos de /bin y /usr/bin, cada comando listado una sola vez.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Uso

```sh
x line uni
```