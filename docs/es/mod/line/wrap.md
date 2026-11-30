---
url: /es/mod/line/wrap.md
---
# x line wrap

Envuelve cada línea de la entrada estándar con un prefijo y un sufijo.


::: tip
Scripting: `wrap_`
:::


## Ejemplos

Envuelve las líneas entre corchetes.

```sh
seq 3 | x line wrap "[" "]"
```

Envuelve las líneas entre comillas dobles.

```sh
seq 3 | x line wrap "\"" "\""
```

## Uso

```sh
x line wrap
```