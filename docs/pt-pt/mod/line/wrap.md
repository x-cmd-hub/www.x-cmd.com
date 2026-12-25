---
url: /pt-pt/mod/line/wrap.md
---
# x line wrap

Envolve cada linha da entrada padrão com um prefixo e um sufixo.


::: tip
Scripting: `wrap_`
:::


## Exemplos

Envolve as linhas em colchetes.

```sh
seq 3 | x line wrap "[" "]"
```

Envolve as linhas em aspas duplas.

```sh
seq 3 | x line wrap "\"" "\""
```

## Utilização

```sh
x line wrap
```