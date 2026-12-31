---
url: /pt-br/mod/line.md
---
# x line

Funções para situações orientadas a linhas


::: tip
A maioria dos subcomandos tem uma variante com sufixo `_` que armazena o resultado na variável `x_` para scripting (ex.: `join_`, `count_`, `indexof_`).
:::

::: tip
`x uni`, `x uno`, `x duo` são atalhos para `x line uni`, `x line uno`, `x line duo`. São operações de conjunto sobre linhas.
:::

::: tip
As famílias `from` e `split` usam shell puro para evitar comandos externos. Para strings grandes, prefira `tr`.
:::


## Exemplo

Deduplicar linhas (como `sort | uniq`, mas mais rápido).

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Juntar linhas com um separador.

```sh
seq 5 | x line join ", "
```

Envolver cada linha com um prefixo e um sufixo.

```sh
seq 3 | x line wrap "[" "]"
```

Formatar cada linha com um padrão no estilo printf.

```sh
seq 3 | x line prf "item_%s\n"
```

Imprimir cada argumento em uma nova linha.

```sh
x line prln a b c
```

Agrupar linhas em pares (saída: pair 1 2, pair 3 4, pair 5 6).

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

Filtrar as linhas que correspondem aos padrões.

```sh
seq 10 | x line minus 3 5 7
```

Analisar uma string separada por dois pontos em linhas.

```sh
x line from "$PATH"
```

Dividir uma string por um separador personalizado.

```sh
x line split ";" "a;b;c"
```

Encontrar o número da linha da primeira correspondência.

```sh
x line indexof pattern file.txt
```

Contar as linhas nos arquivos.

```sh
x line count LICENSE .gitignore
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x line uni](/pt-br/mod/line/uni.md) | Deduplicar as linhas da entrada padrão e imprimir apenas a primeira ocorrência. Usa um conjunto para busca em O(1), mais rápido que `sort | uniq`. |
| [x line duo](/pt-br/mod/line/duo.md) | Encontrar e imprimir as linhas duplicadas da entrada padrão, preservando a ordem da segunda ocorrência. Suporta `-f field` para verificar um campo específico e `-s separator` para separador de campo personalizado. |
| [x line uno](/pt-br/mod/line/uno.md) | Encontrar e imprimir as linhas únicas da entrada padrão, preservando a ordem da primeira ocorrência. |
| [x line join](/pt-br/mod/line/join.md) | Juntar todas as linhas da entrada padrão com um separador especificado. Suporta `--noblank` para pular linhas vazias e `begin`/`end` opcionais para envolver cada elemento. |
| [x line wrap](/pt-br/mod/line/wrap.md) | Envolve cada linha da entrada padrão com um prefixo e um sufixo. |
| [x line count](/pt-br/mod/line/count.md) | Conta linhas da entrada padrão ou de arquivos, equivalente a `wc -l` mas imprime apenas o número. |
| [x line prf](/pt-br/mod/line/prf.md) | Formata e imprime cada linha da entrada padrão usando uma string de formato no estilo printf. |
| [x line prln](/pt-br/mod/line/prln.md) | Imprime os argumentos em linhas separadas. |
| [x line minus](/pt-br/mod/line/minus.md) | Filtra as linhas da entrada padrão removendo as que correspondem aos padrões especificados. |
| [x line args](/pt-br/mod/line/args.md) | Agrupa as linhas da entrada padrão em lotes de n linhas e processa cada lote com uma função de shell. |
| [x line arg1](/pt-br/mod/line/arg1.md) | Passa cada linha da entrada padrão como $1 para uma função de shell, uma linha por vez. |
| [x line from](/pt-br/mod/line/from.md) | Analisa uma string delimitada e imprime cada elemento em uma nova linha. Detecta automaticamente dois-pontos, vírgula ou espaço como separador. |
| [x line fromcomma](/pt-br/mod/line/fromcomma.md) | Analisar uma string separada por vírgulas e imprimir cada elemento em uma nova linha. |
| [x line fromcolon](/pt-br/mod/line/fromcolon.md) | Analisar uma string separada por dois pontos e imprimir cada elemento em uma nova linha. |
| [x line fromeq](/pt-br/mod/line/fromeq.md) | Analisar uma string separada por sinais de igual e imprimir cada elemento em uma nova linha. Útil para analisar pares `key=value` como as variáveis de ambiente. |
| [x line split](/pt-br/mod/line/split.md) | Dividir uma string por um separador especificado e imprimir cada elemento em uma nova linha. |
| [x line indexof](/pt-br/mod/line/indexof.md) | Encontrar o número da linha da primeira linha que contém a string alvo em um arquivo ou na entrada padrão. |
| [x line contain](/pt-br/mod/line/contain.md) | Verificar se um arquivo ou a entrada padrão contém a string alvo, retorna 0 se encontrada. |
