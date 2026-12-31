---
url: /pt-br/mod/line/join.md
---
# x line join

Juntar todas as linhas da entrada padrão com um separador especificado. Suporta `--noblank` para pular linhas vazias e `begin`/`end` opcionais para envolver cada elemento.


::: tip
Scripting: `join_`
:::


## Exemplo

Unir linhas com vírgula e espaço.

```sh
echo -e "a\nb\nc" | x line join ", "
```

Unir linhas com separador pipe.

```sh
seq 3 | x line join " | "
```

Unir linhas pulando as linhas em branco.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Uso

```sh
x line join
```