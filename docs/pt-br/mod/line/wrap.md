---
url: /pt-br/mod/line/wrap.md
---
# x line wrap

Envolve cada linha da entrada padrão com um prefixo e um sufixo.


::: tip
Scripting: `wrap_`
:::


## Exemplo

Envolve as linhas em colchetes.

```sh
seq 3 | x line wrap "[" "]"
```

Envolve as linhas em aspas duplas.

```sh
seq 3 | x line wrap "\"" "\""
```

## Uso

```sh
x line wrap
```