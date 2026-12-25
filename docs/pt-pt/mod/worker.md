---
url: /pt-pt/mod/worker.md
---
# x worker

Gestor de processos worker em segundo plano com início, paragem, consulta, verificação de atividade e listagem.

Isola workers por namespace e nome, e usa a impressão digital do processo para verificar a atividade.


::: tip Comparação dos três: worker = processo persistente em segundo plano (por exemplo, daemon); bgjob = tarefa única em segundo plano; cron = tarefa agendada recorrente.
Vê x bgjob --help para a comparação completa.
:::


## Exemplos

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

Exemplo: iniciar um worker num namespace personalizado

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x worker run](/pt-pt/mod/worker/run.md) | Iniciar um processo worker em segundo plano |
| [x worker stop](/pt-pt/mod/worker/stop.md) | Parar o processo worker especificado e remover o seu ficheiro de estado |
| [x worker isalive](/pt-pt/mod/worker/isalive.md) | Verificar se o processo worker especificado ainda está em execução |
| [x worker info](/pt-pt/mod/worker/info.md) | Mostrar os detalhes do worker |
| [x worker ls](/pt-pt/mod/worker/ls.md) | Listar todos os workers |
