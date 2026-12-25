---
url: /pt-pt/mod/timeout.md
---
# x timeout

Um wrapper portátil do comando `timeout` com recurso automático a busybox/cosmo.

Suporta seleção de sinal, terminação forçada após o tempo limite, modo verboso, primeiro plano e preservação do estado de saída.


::: tip
Para definir um tempo limite numa função de shell em vez de um comando externo, usa o módulo `tmo`
:::

::: tip
Formato de duração: 1s, 1m, 1h, 1d (segundos, minutos, horas, dias)
:::

::: tip
Se o comando terminar antes do tempo limite, sai com o estado de saída do próprio comando
:::


## Exemplos

Exemplo: Executar um comando com tempo limite de 10 segundos

```sh
x timeout 10s command arg1 arg2
```

Exemplo: Executar script com tempo limite de 30s, enviar o sinal TERM

```sh
x timeout -s TERM 30s ./script.sh
```

Exemplo: Executar script com tempo limite de 30s, forçar a terminação após 5s

```sh
x timeout -k 5s 30s ./script.sh
```

Exemplo: Executar um comando com tempo limite, mostrar a saída detalhada

```sh
x timeout --verbose 10s ping example.com
```

Exemplo: Executar um comando com tempo limite, preservar o estado de saída

```sh
x timeout --preserve-status 60s some_command
```

## Utilização

```sh
x timeout [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | Especificar o sinal a enviar quando o tempo limite for atingido |
| `-k`, `--kill-after` |  | Aguardar um período após o tempo limite antes de terminar o processo à força |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--verbose`, `-v` | Mostrar saída detalhada |
| `--preserve-status` | Preservar o estado de saída do comando mesmo quando o tempo limite for atingido |
