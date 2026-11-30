---
url: /es/mod/line/fromeq.md
---
# x line fromeq

Analizar una cadena separada por signos iguales e imprimir cada elemento en una nueva línea. Útil para analizar pares `key=value` como las variables de entorno.


::: tip
Scripting: `fromeq_`
:::


## Ejemplos

Analizar una cadena separada por signos iguales e imprimir cada elemento en una nueva línea.

```sh
x line fromeq "a=b=c"
```

Analizar una variable de entorno (p. ej. HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## Uso

```sh
x line fromeq
```