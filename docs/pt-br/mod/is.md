---
url: /pt-br/mod/is.md
---
# x is

Ferramenta de verificação de valores para conferir se atendem as condições esperadas.

Suporta verificação em lote de vários valores e só retorna sucesso se todos passarem.


::: tip Boas práticas:
1. Verificar valores em lote: 'x is int 1 2 3 4 5'
2. Verificar variáveis não definidas: 'x is unset VAR1 VAR2'
3. Verificar qual arquivo é o mais novo: 'x is newest target src/* lib/*'
:::


## Exemplo

Verificar inteiros: conferir em lote que vários valores são inteiros

```sh
x is int 42 100 -5 0
```

Verificar decimais: conferir em lote que vários valores são decimais

```sh
x is float 3.14 -2.5 .5
```

Verificar positivos: conferir em lote que vários valores são ≥0

```sh
x is positive 1 10 100
```

Verificar negativos: conferir em lote que vários valores são &lt;0

```sh
x is negative -1 -10 -100
```

Verificação de intervalo: conferir se os valores estão em [1,100]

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

Lista delimitada: verificar pertencimento em lista separada por vírgulas

```sh
x is in "b" "a,b,c,d"
```

Verificação de IP: conferir se os valores são endereços IPv4

```sh
x is ip 192.168.1.1 10.0.0.1
```

Idade do arquivo: verificar se o arquivo é mais novo que as correspondências

```sh
x is newest build.tar.gz src/*.c lib/*.h
```

Idade do arquivo: verificar se o arquivo é mais antigo que as correspondências

```sh
x is oldest cache.txt /tmp/*.tmp
```

Verificação de variáveis: conferir se as variáveis não estão definidas

```sh
x is unset TEMP_VAR1 TEMP_VAR2
```

Interativo: verificar se está em uma sessão interativa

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

Adequação: verificar se o ambiente suporta recursos de advise

```sh
x is suitable_advise_env && x advise enable
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x is int](/pt-br/mod/is/int.md) | Verificar se o valor é inteiro. Suporta verificação em lote, todos devem passar |
| [x is float](/pt-br/mod/is/float.md) | Verificar se o valor é decimal (deve conter ponto decimal). Lote suportado |
| [x is positive](/pt-br/mod/is/positive.md) | Verificar se o valor é um inteiro positivo (≥0). Suporta verificação em lote |
| [x is negative](/pt-br/mod/is/negative.md) | Verificar se o valor é um inteiro negativo (&lt;0). Suporta verificação em lote |
| [x is minmax](/pt-br/mod/is/minmax.md) | Verificar se o valor está no intervalo [min,max]. Formato: x is minmax MIN MAX VALUE... |
| [x is eq](/pt-br/mod/is/eq.md) | Verificar se vários valores são iguais. Lê de stdin se não houver argumentos |
| [x is within](/pt-br/mod/is/within.md) | Verificar se o primeiro valor está na lista de candidatos seguinte |
| [x is in](/pt-br/mod/is/in.md) | Verificar pertencimento em uma lista delimitada, por padrão com vírgulas. Use o sufixo como separador: in-, in_, in:, in/, in&#124; para -, _, :, /, &#124;. Ex: x is in a a,b,c |
| [x is ip](/pt-br/mod/is/ip.md) | Verificar se o valor é um endereço IPv4. Suporta verificação em lote |
| [x is newest](/pt-br/mod/is/newest.md) | Verificar se o primeiro arquivo é mais novo que os demais. Suporta curingas |
| [x is oldest](/pt-br/mod/is/oldest.md) | Verificar se o primeiro arquivo é mais antigo que os demais. Suporta curingas |
| [x is unset](/pt-br/mod/is/unset.md) | Verificar se a variável não está definida. Suporta verificação em lote de várias variáveis |
| [x is interactive](/pt-br/mod/is/interactive.md) | Verificar se a sessão atual é interativa (verifica PS1 ou se $- contém i) |
| [x is interactive_tty](/pt-br/mod/is/interactive_tty.md) | Verificar se o stdin é um TTY interativo ([ -t 0 ]) |
| [x is interactiveshell](/pt-br/mod/is/interactiveshell.md) | Verificar se o shell atual é interativo (verifica se $- contém i) |
| [x is repl](/pt-br/mod/is/repl.md) | Verificar se está no modo REPL (verifica $___X_CMD_REPL) |
| [x is stdout2tty](/pt-br/mod/is/stdout2tty.md) | Verificar se o stdout está conectado a um TTY ([ -t 1 ]) |
| [x is wsl](/pt-br/mod/is/wsl.md) | Verificar se está no WSL (verifica uname -r e /proc/version) |
| [x is cygwin](/pt-br/mod/is/cygwin.md) | Verificar se está no Cygwin (verifica OSTYPE e uname -o) |
| [x is msys](/pt-br/mod/is/msys.md) | Verificar se está em um ambiente MSYS/MinGW |
| [x is gitbash](/pt-br/mod/is/gitbash.md) | Verificar se está no Git Bash (com base em MSYS + variáveis específicas do Git) |
| [x is termux](/pt-br/mod/is/termux.md) | Verificar se está no Termux (verifica PREFIX e /data/data/com.termux) |
| [x is ish](/pt-br/mod/is/ish.md) | Verificar se está no iSH (Alpine Linux no iOS) |
| [x is suitable_pkg](/pt-br/mod/is/suitable_pkg.md) | Verificar se o ambiente é adequado para instalação de pacotes |
| [x is suitable_advise_env](/pt-br/mod/is/suitable_advise_env.md) | Verificar se o ambiente suporta advise (precisa de interactive+TTY+TERM) |
| [x is suitable_advise_repl](/pt-br/mod/is/suitable_advise_repl.md) | Verificar se o ambiente suporta recursos de REPL do advise |
