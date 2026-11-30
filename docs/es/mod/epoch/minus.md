---
url: /es/mod/epoch/minus.md
---
# x epoch minus

Calcular la diferencia entre marcas de tiempo, con salida opcional legible


::: tip
¿Cuánto tardó mi tarea? `start=$(x epoch ms)` al principio, `x epoch minus "$start"` al final; añade -H para el formato 1h30m
:::

::: tip
¿Comparar dos marcas de tiempo? `x epoch minus 1710000000 1700000000` da la diferencia directamente
:::


## Ejemplos

Ejemplo: segundos desde esa marca de tiempo hasta ahora

```sh
x epoch minus 1710000000
```

Ejemplo: diferencia entre dos marcas de tiempo (10.000 segundos)

```sh
x epoch minus 1710000000 1700000000
```

Ejemplo: mostrar la diferencia de tiempo en formato 1h30m

```sh
x epoch minus -H 1710000000
```

## Uso

```sh
x epoch minus
```