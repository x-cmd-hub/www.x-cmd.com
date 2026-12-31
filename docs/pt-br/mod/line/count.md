---
url: /pt-br/mod/line/count.md
---
# x line count

Conta linhas da entrada padrão ou de arquivos, equivalente a `wc -l` mas imprime apenas o número.


::: tip
Scripting: `count_`
:::


## Exemplo

Conta linhas em vários arquivos (imprime o total).

```sh
x line count LICENSE .gitignore
```

Conta as linhas da entrada padrão.

```sh
x line count <LICENSE
```

## Uso

```sh
x line count
```