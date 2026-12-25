---
url: /pt-pt/mod/cron.md
---
# x cron

Agendador de tarefas cron leve com add, remove, list e teste de correspondência.

As tarefas são isoladas por namespace, com suporte a fuso horário por namespace.

Tem suporte ao formato de tempo cron padrão (min hour day month dow).

Cada tarefa é armazenada como um diretório que contém o padrão cron, o script cmd

e uma descrição opcional.


::: tip Comparação dos três: cron = tarefa agendada recorrente (missão cron com várias tarefas); bgjob = tarefa única em segundo plano; worker = processo persistente em segundo plano (por exemplo, um daemon).
Vê x bgjob --help para a comparação completa.
:::


## Exemplos

Exemplo: Adicionar uma tarefa com descrição que é executada a cada 5 minutos

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

Exemplo: Adicionar uma tarefa de execução única

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

Exemplo: Listar todas as tarefas

```sh
x cron ls
```

Exemplo: Remover uma tarefa

```sh
x cron rm myjob
```

Exemplo: Testar se a hora atual corresponde a um padrão cron

```sh
x cron match "*/5 * * * *"
```

Exemplo: Testar se um horário específico corresponde a um padrão cron

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

Exemplo: Definir o fuso horário de agendamento do namespace atual

```sh
x cron tz Asia/Shanghai
```

Exemplo: Iniciar o daemon cron

```sh
x cron service start
```

Exemplo: Depurar o daemon de um namespace em primeiro plano

```sh
x cron run --ns mynamespace
```

Exemplo: Acionar manualmente a execução de uma tarefa única

```sh
x cron runonce
```

Exemplo: Executar diretamente uma tarefa específica para a testar

```sh
x cron exec myjob
```

Exemplo: Ver os detalhes da última execução de uma tarefa

```sh
x cron history myjob
```

Exemplo: Ver os detalhes de execução de um carimbo de data/hora específico

```sh
x cron history myjob 1715673705
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cron add](/pt-pt/mod/cron/add.md) | Adicionar uma tarefa cron |
| [x cron rm](/pt-pt/mod/cron/rm.md) | Remover uma tarefa por nome |
| [x cron ls](/pt-pt/mod/cron/ls.md) | Listar todas as tarefas do namespace atual (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd) |
| [x cron match](/pt-pt/mod/cron/match.md) | Testar se um horário corresponde a um padrão cron (usa a hora atual por defeito) |
| [x cron tz](/pt-pt/mod/cron/tz.md) | Configurar o fuso horário do agendamento de tarefas |
| [x cron run](/pt-pt/mod/cron/run.md) | Executar o daemon cron em primeiro plano (loop, verifica e executa as tarefas correspondentes a cada minuto) |
| [x cron runonce](/pt-pt/mod/cron/runonce.md) | Executar uma vez todas as tarefas que correspondem à hora atual (sem loop) |
| [x cron history](/pt-pt/mod/cron/history.md) | Ver os detalhes de execução de uma tarefa cron (mostra a mais recente se o carimbo for omitido) |
| [x cron exec](/pt-pt/mod/cron/exec.md) | Executar diretamente o comando de uma tarefa específica (ignorando a correspondência de horário do cron, para testar) |
| [x cron service](/pt-pt/mod/cron/service.md) | Gerir o daemon cron |
