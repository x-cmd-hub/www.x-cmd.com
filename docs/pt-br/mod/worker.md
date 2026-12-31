---
url: /pt-br/mod/worker.md
---
# x worker

Gerenciador de processos worker em segundo plano com início, parada, consulta, verificação de atividade e listagem.

Isola workers por namespace e nome, e usa a impressão digital do processo para verificar a atividade.


::: tip Comparação de três: worker = processo persistente em segundo plano (por exemplo, daemon); bgjob = tarefa única em segundo plano; cron = tarefa agendada recorrente.
Veja x bgjob --help para a comparação completa.
:::


## Exemplo

Exemplo: iniciar um worker em segundo plano chamado mytask

```sh
x worker run --name mytask -- my_command arg1
```

Exemplo: parar o worker em segundo plano chamado mytask

```sh
x worker stop --name mytask
```

Exemplo: verificar se o worker está ativo

```sh
x worker isalive --name mytask
```

Exemplo: mostrar as informações do worker (PID, hora de início, estado)

```sh
x worker info --name mytask
```

Exemplo: listar todos os workers

```sh
x worker ls
```

Exemplo: iniciar um worker em um namespace personalizado

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x worker run](/pt-br/mod/worker/run.md) | Iniciar um processo worker em segundo plano |
| [x worker stop](/pt-br/mod/worker/stop.md) | Parar o processo worker especificado e remover seu arquivo de estado |
| [x worker isalive](/pt-br/mod/worker/isalive.md) | Verificar se o processo worker especificado ainda está em execução |
| [x worker info](/pt-br/mod/worker/info.md) | Mostrar os detalhes do worker |
| [x worker ls](/pt-br/mod/worker/ls.md) | Listar todos os workers |
