---
url: /pt-pt/mod/str.md
---
# x str

Módulo de manipulação de strings de elevado desempenho, com uma ampla variedade de operações.

Suporta conversão de maiúsculas/minúsculas, recorte, divisão, substituição,

codificação/descodificação, cálculo de hash, etc.

Módulo de baixo nível; a ajuda ao nível de subcomando não é suportada.


::: tip Este é um módulo de baixo nível e elevado desempenho; todos os exemplos de TLDR estão no nível raiz.
Suporta entrada por pipe e também por argumentos.
:::

::: info A família `split` usa `eval` para escrever os resultados num array de shell
do lado do chamador, pelo que só funciona em bash/zsh — não em shells sem

sintaxe de array (por exemplo, dash/sh).

Forma obrigatória:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

O último argumento é o nome do array de destino; a forma here-string é

recomendada para um comportamento consistente entre shells.
:::


## Exemplos

Exemplo: converter a string em maiúsculas

```sh
x str upper hello
```

Exemplo: converter a string em minúsculas através de pipe

```sh
echo "Hello World" | x str lower
```

Exemplo: remover espaços de ambas as pontas

```sh
x str trim "  hello  "
```

Exemplo: remover espaços iniciais

```sh
x str triml "  hello"
```

Exemplo: remover espaços finais

```sh
x str trimr "hello  "
```

Exemplo: fatiar do índice 1 ao 3 (resultado: bc)

```sh
x str slice abcdef 1:3
```

Exemplo: fatiar excluindo o último caractere (resultado: abcde)

```sh
x str slice abcdef 0:-1
```

Exemplo: fatiar excluindo os 2 últimos caracteres (resultado: abcd)

```sh
x str slice abcdef 0:-2
```

Exemplo: fatiar do índice 2 até o fim (resultado: cdef)

```sh
x str slice abcdef 2:
```

Exemplo: fatiar do início até o índice 3 (resultado: abc)

```sh
x str slice abcdef :3
```

Exemplo: fatiar os últimos 3 caracteres (resultado: def)

```sh
x str slice abcdef -3:
```

Exemplo: fatiar de -5 a -2 (resultado: bcd)

```sh
x str slice abcdef -5:-2
```

Exemplo: extrair 3 caracteres a partir do índice 2, estilo C (resultado: cde)

```sh
x str substr abcdef 2 3
```

Exemplo: dividir com here-string, resultados escritos no array arr

```sh
x str split "," arr <<<a,b,c
```

Exemplo: dividir e depois imprimir cada elemento do array

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

Exemplo: dividir por dois pontos e imprimir cada segmento na sua própria linha

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

Exemplo: substituir a primeira ocorrência

```sh
x str replace "hello world" world bash
```

Exemplo: substituir todas as ocorrências

```sh
x str replace_all "a,b,a" a x
```

Exemplo: juntar strings com vírgula

```sh
x str join "," a b c
```

Exemplo: calcular o comprimento da string

```sh
x str len hello
```

Exemplo: verificar se a string começa por 'he'

```sh
x str startswith "hello" "he"
```

Exemplo: verificar se a string termina em 'lo'

```sh
x str endswith "hello" "lo"
```

Exemplo: codificar em Base64

```sh
x str base64 hello
```

Exemplo: descodificar Base64

```sh
x str unbase64 aGVsbG8=
```

Exemplo: calcular o hash MD5

```sh
x str md5 hello
```

Exemplo: calcular o hash SHA256

```sh
x str sha256 hello
```

Exemplo: converter finais de linha DOS para Unix

```sh
x str dos2unix file.txt
```

Exemplo: converter finais de linha Unix para DOS

```sh
x str unix2dos file.txt
```

Exemplo: repetir o caractere 10 vezes

```sh
x str repeat "*" 10
```

Exemplo: localizar o índice da substring

```sh
x str indexof "hello world" world
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x str upper](/pt-pt/mod/str/upper.md) | Converter a string em maiúsculas |
| [x str lower](/pt-pt/mod/str/lower.md) | Converter a string em minúsculas |
| [x str trim](/pt-pt/mod/str/trim.md) | Remover espaços de ambas as pontas |
| [x str triml](/pt-pt/mod/str/triml.md) | Remover espaços iniciais |
| [x str trimr](/pt-pt/mod/str/trimr.md) | Remover espaços finais |
| [x str split](/pt-pt/mod/str/split.md) | Dividir a string por um delimitador |
| [x str replace](/pt-pt/mod/str/replace.md) | Substituir a primeira ocorrência da substring |
| [x str replace_all](/pt-pt/mod/str/replace_all.md) | Substituir todas as ocorrências da substring |
| [x str md5](/pt-pt/mod/str/md5.md) | Calcular o hash MD5 |
| [x str sha256](/pt-pt/mod/str/sha256.md) | Calcular o hash SHA256 |
| [x str base64](/pt-pt/mod/str/base64.md) | Codificação Base64 |
| [x str unbase64](/pt-pt/mod/str/unbase64.md) | Descodificação Base64 |
| [x str join](/pt-pt/mod/str/join.md) | Juntar strings com um separador |
| [x str len](/pt-pt/mod/str/len.md) | Calcular o comprimento da string |
| [x str slice](/pt-pt/mod/str/slice.md) | Extrair substring (índice com base em 0). Dois estilos:
- slice: estilo Python com início:fim separados por dois pontos (ex. 1:3, 0:-1), os índices negativos contam a partir do fim
- substr: estilo C com posição inicial e comprimento (ex. substr str 2 3) |
| [x str startswith](/pt-pt/mod/str/startswith.md) | Verificar se a string começa com o prefixo especificado |
| [x str endswith](/pt-pt/mod/str/endswith.md) | Verificar se a string termina com o sufixo especificado |
| [x str indexof](/pt-pt/mod/str/indexof.md) | Encontrar o índice da substring na string |
| [x str repeat](/pt-pt/mod/str/repeat.md) | Repetir a string o número de vezes especificado |
| [x str work](/pt-pt/mod/str/work.md) | Framework de processamento de strings em lote |
| [x str ml](/pt-pt/mod/str/ml.md) | Processamento de texto com várias linhas (wrap, trim, etc.) |
| [x str regex](/pt-pt/mod/str/regex.md) | Correspondência por expressão regular |
| [x str dos2unix](/pt-pt/mod/str/dos2unix.md) | Converter finais de linha DOS/Windows para Unix |
| [x str unix2dos](/pt-pt/mod/str/unix2dos.md) | Converter finais de linha Unix para DOS/Windows |
