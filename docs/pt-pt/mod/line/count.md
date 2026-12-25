---
url: /pt-pt/mod/line/count.md
---
# x line count

Conta linhas da entrada padrão ou de ficheiros, equivalente a `wc -l` mas imprime apenas o número.


::: tip
Scripting: `count_`
:::


## Exemplos

Conta linhas em vários ficheiros (imprime o total).

```sh
x line count LICENSE .gitignore
```

Conta as linhas da entrada padrão.

```sh
x line count <LICENSE
```

## Utilização

```sh
x line count
```