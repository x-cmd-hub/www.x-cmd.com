---
url: /pt-pt/mod/line.md
---
# x line

Funções para situações orientadas a linhas


::: tip
A maioria dos subcomandos tem uma variante com sufixo `_` que armazena o resultado na variável `x_` para scripting (ex.: `join_`, `count_`, `indexof_`).
:::

::: tip
`x uni`, `x uno`, `x duo` são atalhos para `x line uni`, `x line uno`, `x line duo`. São operações de conjuntos sobre linhas.
:::

::: tip
As famílias `from` e `split` usam shell puro para evitar comandos externos. Para strings grandes, dá preferência a `tr`.
:::


## Exemplos

Remover linhas duplicadas (como `sort | uniq`, mas mais rápido).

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

Imprimir cada argumento numa nova linha.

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

Contar as linhas nos ficheiros.

```sh
x line count LICENSE .gitignore
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x line uni](/pt-pt/mod/line/uni.md) | Remover as linhas duplicadas da entrada padrão e imprimir apenas a primeira ocorrência. Usa um conjunto para pesquisa em O(1), mais rápido do que `sort | uniq`. |
| [x line duo](/pt-pt/mod/line/duo.md) | Encontrar e imprimir as linhas duplicadas da entrada padrão, preservando a ordem da segunda ocorrência. Suporta `-f field` para verificar um campo específico e `-s separator` para um separador de campos personalizado. |
| [x line uno](/pt-pt/mod/line/uno.md) | Encontrar e imprimir as linhas únicas da entrada padrão, preservando a ordem da primeira ocorrência. |
| [x line join](/pt-pt/mod/line/join.md) | Juntar todas as linhas da entrada padrão com um separador especificado. Suporta `--noblank` para saltar linhas vazias e `begin`/`end` opcionais para envolver cada elemento. |
| [x line wrap](/pt-pt/mod/line/wrap.md) | Envolve cada linha da entrada padrão com um prefixo e um sufixo. |
| [x line count](/pt-pt/mod/line/count.md) | Conta linhas da entrada padrão ou de ficheiros, equivalente a `wc -l` mas imprime apenas o número. |
| [x line prf](/pt-pt/mod/line/prf.md) | Formata e imprime cada linha da entrada padrão usando uma string de formato no estilo printf. |
| [x line prln](/pt-pt/mod/line/prln.md) | Imprime os argumentos em linhas separadas. |
| [x line minus](/pt-pt/mod/line/minus.md) | Filtra as linhas da entrada padrão removendo as que correspondem aos padrões especificados. |
| [x line args](/pt-pt/mod/line/args.md) | Agrupa as linhas da entrada padrão em lotes de n linhas e processa cada lote com uma função de shell. |
| [x line arg1](/pt-pt/mod/line/arg1.md) | Passa cada linha da entrada padrão como $1 para uma função de shell, uma linha de cada vez. |
| [x line from](/pt-pt/mod/line/from.md) | Analisa uma string delimitada e imprime cada elemento numa nova linha. Deteta automaticamente dois-pontos, vírgula ou espaço como separador. |
| [x line fromcomma](/pt-pt/mod/line/fromcomma.md) | Analisar uma string separada por vírgulas e imprimir cada elemento numa nova linha. |
| [x line fromcolon](/pt-pt/mod/line/fromcolon.md) | Analisar uma string separada por dois pontos e imprimir cada elemento numa nova linha. |
| [x line fromeq](/pt-pt/mod/line/fromeq.md) | Analisar uma string separada por sinais de igual e imprimir cada elemento numa nova linha. Útil para analisar pares `key=value` como as variáveis de ambiente. |
| [x line split](/pt-pt/mod/line/split.md) | Dividir uma string por um separador especificado e imprimir cada elemento numa nova linha. |
| [x line indexof](/pt-pt/mod/line/indexof.md) | Encontrar o número da linha da primeira linha que contém a string alvo num ficheiro ou na entrada padrão. |
| [x line contain](/pt-pt/mod/line/contain.md) | Verificar se um ficheiro ou a entrada padrão contém a string alvo, devolve 0 se for encontrada. |
