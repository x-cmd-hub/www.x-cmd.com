---
url: /pt-br/mod/timeout.md
---
# x timeout

Um wrapper portátil do comando `timeout` com recurso automático a busybox/cosmo.

Suporta seleção de sinal, terminação forçada após o tempo limite, modo verboso, primeiro plano e preservação do status de saída.


::: tip
Para definir um tempo limite numa função de shell em vez de um comando externo, use o módulo `tmo`
:::

::: tip
Formato de duração: 1s, 1m, 1h, 1d (segundos, minutos, horas, dias)
:::

::: tip
Se o comando terminar antes do tempo limite, sai com o status de saída do próprio comando
:::


## Exemplo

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

Exemplo: Executar um comando com tempo limite, preservar o status de saída

```sh
x timeout --preserve-status 60s some_command
```

## Uso

```sh
x timeout [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | Especificar o sinal a enviar quando o tempo limite for atingido |
| `-k`, `--kill-after` |  | Aguardar um período após o tempo limite antes de terminar o processo à força |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--verbose`, `-v` | Mostrar saída detalhada |
| `--preserve-status` | Preservar o status de saída do comando mesmo quando o tempo limite for atingido |
