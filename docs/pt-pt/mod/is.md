---
url: /pt-pt/mod/is.md
---
# x is

Ferramenta de verificação de valores para confirmar se cumprem as condições esperadas.

Suporta verificação em lote de vários valores e só devolve sucesso se todos passarem.


::: tip Boas práticas:
1. Verificar valores em lote: 'x is int 1 2 3 4 5'
2. Verificar variáveis não definidas: 'x is unset VAR1 VAR2'
3. Verificar qual o ficheiro mais recente: 'x is newest target src/* lib/*'
:::


## Exemplos

Verificar inteiros: confirmar em lote que vários valores são inteiros

```sh
x is int 42 100 -5 0
```

Verificar decimais: confirmar em lote que vários valores são decimais

```sh
x is float 3.14 -2.5 .5
```

Verificar positivos: confirmar em lote que vários valores são ≥0

```sh
x is positive 1 10 100
```

Verificar negativos: confirmar em lote que vários valores são &lt;0

```sh
x is negative -1 -10 -100
```

Verificação de intervalo: confirmar se os valores estão em [1,100]

```sh
x is minmax 1 100 50 75
```

Igualdade: verificar se todos os valores são iguais

```sh
x is eq "a" "a" "a"
```

Membro: verificar se o valor está na lista de candidatos

```sh
x is within "ok" pending success failed
```

Lista delimitada: verificar a pertença a uma lista separada por vírgulas

```sh
x is in "b" "a,b,c,d"
```

Verificação de IP: confirmar se os valores são endereços IPv4

```sh
x is ip 192.168.1.1 10.0.0.1
```

Idade do ficheiro: verificar se o ficheiro é mais recente do que as correspondências

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

Idade do ficheiro: verificar se o ficheiro é mais antigo do que as correspondências

```sh
x is oldest cache.txt /tmp/*.tmp
```

Verificação de variáveis: confirmar se as variáveis não estão definidas

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

Interativo: verificar se está numa sessão interativa

```sh
x is interactive && echo "Interactive" || echo "Script"
```

WSL: verificar se está no Subsistema Windows para Linux

```sh
x is wsl && echo "In WSL"
```

Termux: verificar se está no terminal Termux do Android

```sh
x is termux && echo "In Termux"
```

Adequação: verificar se o ambiente tem suporte aos recursos de advise

```sh
x is suitable_advise_env && x advise enable
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x is int](/pt-pt/mod/is/int.md) | Verificar se o valor é inteiro. Suporta verificação em lote, todos têm de passar |
| [x is float](/pt-pt/mod/is/float.md) | Verificar se o valor é decimal (tem de conter ponto decimal). Suporta lote |
| [x is positive](/pt-pt/mod/is/positive.md) | Verificar se o valor é um inteiro positivo (≥0). Suporta verificação em lote |
| [x is negative](/pt-pt/mod/is/negative.md) | Verificar se o valor é um inteiro negativo (&lt;0). Suporta verificação em lote |
| [x is minmax](/pt-pt/mod/is/minmax.md) | Verificar se o valor está no intervalo [min,max]. Formato: x is minmax MIN MAX VALUE... |
| [x is eq](/pt-pt/mod/is/eq.md) | Verificar se vários valores são iguais. Lê do stdin se não houver argumentos |
| [x is within](/pt-pt/mod/is/within.md) | Verificar se o primeiro valor está na lista de candidatos seguinte |
| [x is in](/pt-pt/mod/is/in.md) | Verificar a pertença a uma lista delimitada, por predefinição com vírgulas. Usa o sufixo como separador: in-, in_, in:, in/, in&#124; para -, _, :, /, &#124;. Ex: x is in a a,b,c |
| [x is ip](/pt-pt/mod/is/ip.md) | Verificar se o valor é um endereço IPv4. Suporta verificação em lote |
| [x is newest](/pt-pt/mod/is/newest.md) | Verificar se o primeiro ficheiro é mais recente do que os restantes. Suporta wildcards |
| [x is oldest](/pt-pt/mod/is/oldest.md) | Verificar se o primeiro ficheiro é mais antigo do que os restantes. Suporta wildcards |
| [x is unset](/pt-pt/mod/is/unset.md) | Verificar se a variável não está definida. Suporta verificação em lote de várias variáveis |
| [x is interactive](/pt-pt/mod/is/interactive.md) | Verificar se a sessão atual é interativa (verifica PS1 ou se $- contém i) |
| [x is interactive_tty](/pt-pt/mod/is/interactive_tty.md) | Verificar se o stdin é um TTY interativo ([ -t 0 ]) |
| [x is interactiveshell](/pt-pt/mod/is/interactiveshell.md) | Verificar se a shell atual é interativa (verifica se $- contém i) |
| [x is repl](/pt-pt/mod/is/repl.md) | Verificar se está no modo REPL (verifica $___X_CMD_REPL) |
| [x is stdout2tty](/pt-pt/mod/is/stdout2tty.md) | Verificar se o stdout está ligado a um TTY ([ -t 1 ]) |
| [x is wsl](/pt-pt/mod/is/wsl.md) | Verificar se está no WSL (verifica uname -r e /proc/version) |
| [x is cygwin](/pt-pt/mod/is/cygwin.md) | Verificar se está no Cygwin (verifica OSTYPE e uname -o) |
| [x is msys](/pt-pt/mod/is/msys.md) | Verificar se está num ambiente MSYS/MinGW |
| [x is gitbash](/pt-pt/mod/is/gitbash.md) | Verificar se está no Git Bash (com base em MSYS + variáveis específicas do Git) |
| [x is termux](/pt-pt/mod/is/termux.md) | Verificar se está no Termux (verifica PREFIX e /data/data/com.termux) |
| [x is ish](/pt-pt/mod/is/ish.md) | Verificar se está no iSH (Alpine Linux no iOS) |
| [x is suitable_pkg](/pt-pt/mod/is/suitable_pkg.md) | Verificar se o ambiente é adequado para a instalação de pacotes |
| [x is suitable_advise_env](/pt-pt/mod/is/suitable_advise_env.md) | Verificar se o ambiente tem suporte a advise (precisa de interactive+TTY+TERM) |
| [x is suitable_advise_repl](/pt-pt/mod/is/suitable_advise_repl.md) | Verificar se o ambiente tem suporte aos recursos de REPL do advise |
