---
url: /pt-br/mod/cutt.md
---
# x cutt

imprimir em forma tabular usando dados matriciais

## Exemplo

Selecionar as linhas 1-3 e a coluna 2 de dados separados por espaços

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2
```

O comando `x ascii` envia uma tabela TSV para o pipe. `x cutt --tab` seleciona as linhas 100-N e as colunas 1, 3 e 6 até o final.

```sh
x ascii | x cutt --tab 100:-10 1,3,6:
```

Especificar dois pontos como delimitador com -d e selecionar a coluna 2 de todas as linhas

```sh
printf 'a1:b1:c1
a2:b2:c2
' | x cutt -d : : 2
```

Exibir os dados da segunda coluna das linhas 1 a 3 nos dados matriciais

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2

```

Exibir os dados da segunda coluna das linhas 1 e 3 nos dados matriciais

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1,3 2

```

Usar --tab para forçar uma saída separada por tabulações em dados TSV

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --tab : 1,3

```

Usar --normal para ignorar a detecção de tabulações e forçar a divisão por espaços em branco com saída separada por espaços

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --normal : 1,3

```

Usar -d para especificar um delimitador de dois pontos personalizado

```sh
printf 'a1:b1:c1\na2:b2:c2\na3:b3:c3\n' | x cutt -d : : 2

```

## Uso

```sh
x cutt [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Intervalo de linhas [início:fim]. Início e fim são índices baseados em 1. Use um único número para uma única linha. Um número negativo indica um deslocamento a partir do fim do arquivo (por exemplo, -1 é a última linha, -2 é a penúltima). Os intervalos são inclusivos. |
| `#2` | Intervalo de colunas [início:fim]. Início e fim são índices baseados em 1. Use um único número para uma única coluna. Um número negativo indica um deslocamento a partir do fim da linha (por exemplo, -1 é a última coluna, -2 é a penúltima). Os intervalos são inclusivos. |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-d` |  | Especificar o caractere ou string delimitador usado para separar as colunas nos dados de entrada. Se omitido, o comando tenta detectar automaticamente o delimitador. |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--auto` | Modo padrão. Lê a primeira linha de entrada; se ela contiver um caractere de tabulação (\t), tanto o separador de campos de entrada quanto o de saída são definidos como tabulação. Caso contrário, recorre-se à divisão por espaços em branco padrão do AWK. |
| `--tab`, `--tsv` | Forçar o tabulador como separador de campos tanto para a entrada quanto para a saída. |
| `--normal` | Usar o separador de campos padrão do AWK. Os campos são divididos por espaços em branco (espaços, tabulações etc.) e os campos de saída são unidos por um único espaço. Nenhuma detecção automática é realizada. |
