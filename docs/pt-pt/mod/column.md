---
url: /pt-pt/mod/column.md
---
# x column

Reimplementação em awk do GNU `column`, 100% compatível — alinha texto delimitado numa tabela ou dispõe linhas em colunas lado a lado; a linha de título é automaticamente invertida em tty; o modo tabela oferece cor por coluna e sublinhado a cada N linhas


::: tip
Usa como `column` diretamente: `x column -t -s : file` equivale a GNU `column -t -s : file`, opções primeiro
:::

::: tip
`--tsv` é a forma curta de `-t -s $'\t'`; `--csv` passa a entrada por `x tsv fromcsv` e depois formata-a em tabela como TSV, com o tratamento correto de campos entre aspas
:::

::: tip
O delimitador predefinido é o espaço em branco, e as sequências consecutivas são agrupadas (igual ao GNU column); usa -n para manter células vazias
:::

::: tip
Sem -t entra no modo de preenchimento: cada linha é uma entrada, disposta em colunas lado a lado dentro de `-c <width>` (por defeito, a largura do terminal, com 80 como reserva); perfeito para `ls | x column`
:::

::: tip
A cor tem em conta o tty: a linha de título (linha 1) é apresentada em vídeo invertido (`\033[7m...\033[0m`) quando stdout é um terminal, e em bytes puros quando em pipe — assim `... | grep` continua limpo
:::

::: tip
NO_COLOR=1 para desativar, --color para forçar a ativação, --no-color para forçar a desativação
:::

::: tip
Shell + awk puro por dentro: a análise fica em lib/main, o alinhamento e a cor em lib/awk/table.awk e lib/awk/fill.awk
:::

::: tip
Substituto direto em ambientes sem `column` (contentores busybox, imagens Alpine, rootfs mínimo): funciona desde que haja dash + awk, sem dependências extra
:::


## Exemplos

Exemplo: formatar em tabela a forma TSV de /etc/passwd

```sh
x passwd --tsv | x column --tsv
```

Exemplo: formatar em tabela a saída de epoch river (TSV automático quando em pipe)

```sh
x epoch river | x column --tsv
```

Exemplo: formatar em tabela a saída CSV (--csv trata internamente os campos entre aspas)

```sh
x csv file.csv | x column --csv
```

Exemplo: formatar em tabela a saída de `ps` (espaços por predefinição, as sequências são agrupadas)

```sh
ps -eo pid,user,comm | x column -t
```

Cenário: sem -t: dispor a saída de `ls` em colunas lado a lado (ajustada à largura do terminal)

```sh
ls | x column
```

Cenário: forçar saída sem cor (respeita a convenção NO_COLOR)

```sh
NO_COLOR=1 x column -t -s : file
```

Cenário: forçar as cores e encaminhar por pipe para `less -R` para paginação

```sh
x column -t -s : --color file | less -R
```

## Utilização

```sh
x column
```