---
url: /pt-pt/mod/line/join.md
---
# x line join

Juntar todas as linhas da entrada padrão com um separador especificado. Suporta `--noblank` para saltar linhas vazias e `begin`/`end` opcionais para envolver cada elemento.


::: tip
Scripting: `join_`
:::


## Exemplos

Unir linhas com vírgula e espaço.

```sh
echo -e "a\nb\nc" | x line join ", "
```

Unir linhas com o separador pipe.

```sh
seq 3 | x line join " | "
```

Unir linhas saltando as linhas em branco.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Utilização

```sh
x line join
```