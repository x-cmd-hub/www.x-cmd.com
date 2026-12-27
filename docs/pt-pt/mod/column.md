---
url: /pt-pt/mod/column.md
---
# x column

Reimplementação em awk do GNU `column`, 100% compatível — alinhe texto delimitado em uma tabela ou disposicione linhas em colunas lado a lado; a linha de título é automaticamente invertida em tty; o modo tabela oferece cor por coluna e sublinhado a cada N linhas


::: tip
Use como `column` diretamente: `x column -t -s : file` equivale a GNU `column -t -s : file`, opções primeiro
:::

::: tip
`--tsv` é a forma curta de `-t -s $'\t'`; `--csv` passa a entrada por `x tsv fromcsv` e depois a formata em tabela como TSV, com o tratamento correto de campos entre aspas
:::

::: tip
O delimitador padrão é o espaço em branco, e sequências consecutivas são agrupadas (igual ao GNU column); use -n para manter células vazias
:::

::: tip
Sem -t entra o modo de preenchimento: cada linha é uma entrada, disposta em colunas lado a lado dentro de `-c <width>` (por padrão, a largura do terminal, com 80 como reserva); perfeito para `ls | x column`
:::

::: tip
A cor tem ciência do tty: a linha de título (linha 1) é exibida em vídeo invertido (`\033[7m...\033[0m`) quando stdout é um terminal, e bytes puros quando canalizado — assim `... | grep` continua limpo
:::

::: tip
NO_COLOR=1 para desativar, --color para forçar a ativação, --no-color para forçar a desativação
:::

::: tip
Shell + awk puro por dentro: a análise fica em lib/main, o alinhamento e a cor em lib/awk/table.awk e lib/awk/fill.awk
:::

::: tip
Substituto direto em ambientes sem `column` (contêineres busybox, imagens Alpine, rootfs mínimo): funciona desde que haja dash + awk, sem dependências extras
:::


## Exemplos

Exemplo: formatar em tabela a forma TSV de /etc/passwd

```sh
x passwd --tsv | x column --tsv
```

Exemplo: formatar em tabela a saída de epoch river (TSV automático quando canalizado)

```sh
x epoch river | x column --tsv
```

Exemplo: formatar em tabela a saída CSV (--csv trata internamente os campos entre aspas)

```sh
x csv file.csv | x column --csv
```

Exemplo: formatar em tabela a saída de `ps` (espaços por padrão, sequências são agrupadas)

```sh
ps -eo pid,user,comm | x column -t
```

Cenário: sem -t: disponha a saída de `ls` em colunas lado a lado (ajustado à largura do terminal)

```sh
ls | x column
```

Cenário: forçar saída sem cor (respeita a convenção NO_COLOR)

```sh
NO_COLOR=1 x column -t -s : file
```

Cenário: forçar as cores e canalizar para `less -R` para paginação

```sh
x column -t -s : --color file | less -R
```

## Utilização

```sh
x column
```