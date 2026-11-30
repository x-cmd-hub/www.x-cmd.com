---
url: /es/mod/line.md
---
# x line

Funciones para situaciones orientadas a líneas


::: tip
La mayoría de los subcomandos tienen una variante con sufijo `_` que almacena el resultado en la variable `x_` para scripting (p. ej. `join_`, `count_`, `indexof_`).
:::

::: tip
`x uni`, `x uno`, `x duo` son atajos de `x line uni`, `x line uno`, `x line duo`. Son operaciones de conjunto sobre líneas.
:::

::: tip
Las familias `from` y `split` usan shell puro para evitar comandos externos. Para cadenas grandes, prefiere `tr`.
:::


## Ejemplos

Deduplicar líneas (como `sort | uniq`, pero más rápido).

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Unir líneas con un separador.

```sh
seq 5 | x line join ", "
```

Envolver cada línea con un prefijo y un sufijo.

```sh
seq 3 | x line wrap "[" "]"
```

Formatear cada línea con un patrón tipo printf.

```sh
seq 3 | x line prf "item_%s\n"
```

Imprimir cada argumento en una línea nueva.

```sh
x line prln a b c
```

Agrupar líneas en parejas (salida: pair 1 2, pair 3 4, pair 5 6).

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

Filtrar las líneas que coinciden con los patrones.

```sh
seq 10 | x line minus 3 5 7
```

Analizar una cadena separada por dos puntos en líneas.

```sh
x line from "$PATH"
```

Dividir una cadena por un separador personalizado.

```sh
x line split ";" "a;b;c"
```

Encontrar el número de línea de la primera coincidencia.

```sh
x line indexof pattern file.txt
```

Contar las líneas de los archivos.

```sh
x line count LICENSE .gitignore
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x line uni](/es/mod/line/uni.md) | Deduplicar las líneas de la entrada estándar y mostrar solo la primera aparición. Usa un conjunto para búsqueda O(1), más rápido que `sort | uniq`. |
| [x line duo](/es/mod/line/duo.md) | Encontrar e imprimir las líneas duplicadas de la entrada estándar, conservando el orden de su segunda aparición. Admite `-f field` para comprobar un campo concreto y `-s separator` para un separador de campos personalizado. |
| [x line uno](/es/mod/line/uno.md) | Encontrar e imprimir las líneas únicas de la entrada estándar, conservando el orden de su primera aparición. |
| [x line join](/es/mod/line/join.md) | Unir todas las líneas de la entrada estándar con un separador indicado. Admite `--noblank` para omitir líneas vacías y `begin`/`end` opcionales para envolver cada elemento. |
| [x line wrap](/es/mod/line/wrap.md) | Envuelve cada línea de la entrada estándar con un prefijo y un sufijo. |
| [x line count](/es/mod/line/count.md) | Cuenta las líneas de la entrada estándar o de archivos, equivalente a `wc -l` pero solo devuelve el número. |
| [x line prf](/es/mod/line/prf.md) | Formatea e imprime cada línea de la entrada estándar usando una cadena de formato al estilo printf. |
| [x line prln](/es/mod/line/prln.md) | Imprime los argumentos en líneas separadas. |
| [x line minus](/es/mod/line/minus.md) | Filtra las líneas de la entrada estándar eliminando las que coinciden con los patrones indicados. |
| [x line args](/es/mod/line/args.md) | Agrupa las líneas de la entrada estándar en lotes de n líneas y procesa cada lote con una función de shell. |
| [x line arg1](/es/mod/line/arg1.md) | Pasa cada línea de la entrada estándar como $1 a una función de shell, una línea a la vez. |
| [x line from](/es/mod/line/from.md) | Analiza una cadena delimitada e imprime cada elemento en una línea nueva. Detecta automáticamente como separador dos puntos, coma o espacio. |
| [x line fromcomma](/es/mod/line/fromcomma.md) | Analizar una cadena separada por comas e imprimir cada elemento en una nueva línea. |
| [x line fromcolon](/es/mod/line/fromcolon.md) | Analizar una cadena separada por dos puntos e imprimir cada elemento en una nueva línea. |
| [x line fromeq](/es/mod/line/fromeq.md) | Analizar una cadena separada por signos iguales e imprimir cada elemento en una nueva línea. Útil para analizar pares `key=value` como las variables de entorno. |
| [x line split](/es/mod/line/split.md) | Dividir una cadena por un separador especificado e imprimir cada elemento en una nueva línea. |
| [x line indexof](/es/mod/line/indexof.md) | Encontrar el número de línea de la primera línea que contiene la cadena objetivo en un archivo o en la entrada estándar. |
| [x line contain](/es/mod/line/contain.md) | Comprobar si un archivo o la entrada estándar contiene la cadena objetivo, devuelve 0 si se encuentra. |
