---
url: /es/mod/seq/awk.md
---
# x seq awk

Usa `x seq awk <range> '<awk-body>'` para ejecutar un programa awk completo. La iteración la gestiona internamente awk. El cuerpo de awk debe definir el cuerpo de una función `iter(e)` (por defecto: `{ print e; }`). También puedes incluir bloques BEGIN/END para la preparación y el cierre.

## Ejemplos

Imprime 2, 4, 6, 8, 10 usando el modo awk completo.

```sh
x seq awk 1:5 '{ print e * 2; }'
```

Calcula la suma de 1..5 e imprime el resultado.

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## Uso

```sh
x seq awk
```