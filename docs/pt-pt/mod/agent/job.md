---
url: /pt-pt/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

Gerir tarefas iterativas de longo prazo (criar, executar, monitorizar, parar)


::: tip Fluxo de trabalho do job explicado:
1. run cria a tarefa, a IA gera automaticamente o plano de execução e itera
2. Em cada iteração a IA executa uma subtarefa e atualiza o progresso
3. Para quando todas as subtarefas são concluídas ou max-iterations é atingido, e gera DONE.md
4. Usa status a qualquer momento para ver o progresso, stop para forçar a interrupção



init, iter e exec são implementações internas. Os utilizadores criam as tarefas através de run.
:::

::: tip Dicas de utilização do job-id:
- ID personalizado: `x agent run --job-id fix-bug-123 "Fix login"`
- Acompanhamento entre comandos: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- ID predefinido: formato de timestamp, ex.: 260527_193035
:::

::: tip Opções de formato de saída:
- Predefinição (tty): tabela interativa com ações selecionáveis
- --tsv: separado por tabulações, bom para filtrar na CLI `x agent job ls --active | grep error`
- --yml: estruturado em YAML, bom para análise por IA e scripts
- --csv: separado por vírgulas, compatível com Excel
:::


## Exemplos

Exemplo: criar e executar uma tarefa, iterar automaticamente até à conclusão

```sh
x agent run "Refactor authentication module"
```

Exemplo: job-id especificado + limite de iterações, fácil de acompanhar

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

Exemplo: lista YAML de tarefas ativas (analisável por IA)

```sh
x agent job ls --yml --active
```

Exemplo: ver o estado completo da tarefa (YAML com lista de ficheiros e estado de execução)

```sh
x agent job status --job-id auth-fix --yml
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | Listar todas as tarefas com vários formatos e filtros |
| [x agent job status](#x-agent-job-status) | Ver o estado detalhado de uma única tarefa (progresso, iterações, ficheiros, estado de execução).

Realce colorido em tty, dados estruturados puros com --yml. |
| [x agent job run](#x-agent-job-run) | Executar uma tarefa usando uma configuração de agente predefinida, construir o prompt automaticamente e executar. |
| [x agent job stop](#x-agent-job-stop) | Parar o processo em segundo plano da tarefa especificada (o estado é preservado) |
| [x agent job retry](#x-agent-job-retry) | Reexecutar uma tarefa existente, preservar a descrição/configuração, limpar o estado de execução antigo |
| [x agent job rm](#x-agent-job-rm) | Remover o diretório da tarefa especificada (as tarefas em execução têm de ser paradas primeiro) |


### x agent job ls

Listar todas as tarefas com vários formatos e filtros


- **Exemplos**:

Exemplo: seleção interativa no terminal, TSV caso contrário

```sh
x agent job ls
```

Exemplo: lista YAML de tarefas ativas (legível por IA)

```sh
x agent job ls --active --yml
```

Exemplo: exportação CSV das tarefas concluídas

```sh
x agent job ls --completed --csv > done.csv
```

Exemplo: lista YAML de tarefas com falha

```sh
x agent job ls --failed --yml
```

Exemplo: ver tarefas num diretório personalizado

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Utilização**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--job-dir` |  | Especificar o diretório pai das tarefas (predefinição ~/.x-cmd/data/agent/job/) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--active` | Mostrar apenas tarefas ativas (com PLAN.md mas sem DONE.md) |
| `--completed` | Mostrar apenas tarefas concluídas (com DONE.md) |
| `--failed` | Mostrar apenas tarefas com falha (ERROR.md presente ou código de saída diferente de 0) |
| `--csv` | Formato CSV (adequado para importação no Excel) |
| `--tsv` | Formato TSV (predefinição fora de tty, adequado para pipes) |
| `--yml` | Formato YAML (estruturado, adequado para análise por IA e scripts) |
| `--app` | Modo de aplicação interativa (predefinição em tty, permite ver/eliminar os itens selecionados) |


### x agent job status

Ver o estado detalhado de uma única tarefa (progresso, iterações, ficheiros, estado de execução).

Realce colorido em tty, dados estruturados puros com --yml.



::: tip Descrição dos campos de saída do status:
- job/jobdir: ID da tarefa e caminho completo do diretório
- status: estado da tarefa (active/completed/failed/interrupted/unknown)
- running: se o processo em segundo plano está ativo (via worker isalive)
- progress: percentagem de conclusão e progresso do TODO
- iteration: iterações atuais / máximas
- ai: estado da IA, tipo de trabalho, sinal de saída, recomendação
- stats: ficheiros modificados, estado dos testes, número de respostas
- time: timestamps de criação e atualização
- core_files: lista de ficheiros principais (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md etc.)
- response_files: lista de ficheiros de resposta de iterações anteriores

--yml campos estáveis: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description valores de status: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Exemplos**:

Exemplo: ver o estado da tarefa mais recente (colorido)

```sh
x agent job status
```

Exemplo: job-id especificado, saída YAML (analisável por IA)

```sh
x agent job status --job-id mytask --yml
```

Exemplo: ver pelo caminho do diretório

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

Exemplo: obter o estado e resumir via IA

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

Exemplo: formato otimizado para LLM com guia de leitura e conteúdo do DONE.md

```sh
x agent job status --llms
```

- **Utilização**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório da tarefa (argumento posicional, alternativa ao --job-dir) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--job-dir` |  | Especificar o caminho do diretório da tarefa |
| `--job-id` |  | Especificar o ID da tarefa (mais conveniente, sem caminho completo) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Forçar saída YAML pura (sem cores, estruturada, adequada para IA) |
| `--llms` | Saída otimizada para LLM (guia de leitura + dados YAML + conteúdo do DONE.md embebido automaticamente) |


### x agent job run

Executar uma tarefa usando uma configuração de agente predefinida, construir o prompt automaticamente e executar.



::: tip Alias abreviado: `x agent run` é equivalente a `x agent job run`
Consulta `x agent run --help` para ver os parâmetros e exemplos completos
:::


- **Utilização**:

```sh
x agent job run
```

### x agent job stop

Parar o processo em segundo plano da tarefa especificada (o estado é preservado)


- **Exemplos**:

Exemplo: parar a tarefa especificada

```sh
x agent job stop --job-id job-260527_193035
```

Exemplo: parar a primeira tarefa em execução

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Utilização**:

```sh
x agent job stop [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--job-id` |  | ID da tarefa a parar |


### x agent job retry

Reexecutar uma tarefa existente, preservar a descrição/configuração, limpar o estado de execução antigo


- **Exemplos**:

Exemplo: reexecutar a tarefa existente my-task

```sh
x agent job retry --job-id my-task
```

Exemplo: reexecutar mantendo o plano existente

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Utilização**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--job-id` |  | ID da tarefa a reexecutar (já tem de existir) |
| `--job-dir` |  | Especificar o diretório pai das tarefas |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--keep-plan` | Manter o PLAN.md existente, não voltar a gerar |
| `--max-iterations` | Número máximo de iterações para a reexecução |
| `--harness` | Especificar o harness de IA |


### x agent job rm

Remover o diretório da tarefa especificada (as tarefas em execução têm de ser paradas primeiro)


- **Exemplos**:

Exemplo: remover a tarefa my-task

```sh
x agent job rm --job-id my-task
```

- **Utilização**:

```sh
x agent job rm [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--job-id` |  | ID da tarefa a remover |
| `--job-dir` |  | Especificar o diretório pai das tarefas |
