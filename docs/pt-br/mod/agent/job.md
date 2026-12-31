---
url: /pt-br/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

Gerenciar tarefas iterativas de longo prazo (criar, executar, monitorar, parar)


::: tip Fluxo de trabalho do job explicado:
1. run cria a tarefa, a IA gera automaticamente o plano de execução e itera
2. A cada iteração a IA executa uma subtarefa e atualiza o progresso
3. Para quando todas as subtarefas são concluídas ou max-iterations é atingido, e gera DONE.md
4. Use status a qualquer momento para ver o progresso, stop para forçar a interrupção



init, iter e exec são implementações internas. Os usuários criam as tarefas por meio de run.
:::

::: tip Dicas de uso do job-id:
- ID personalizado: `x agent run --job-id fix-bug-123 "Fix login"`
- Rastreamento entre comandos: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- ID padrão: formato de carimbo de data/hora, ex.: 260527_193035
:::

::: tip Opções de formato de saída:
- Padrão (tty): tabela interativa com ações selecionáveis
- --tsv: separado por tabulações, bom para filtrar na CLI `x agent job ls --active | grep error`
- --yml: estruturado em YAML, bom para análise por IA e scripts
- --csv: separado por vírgulas, compatível com Excel
:::


## Exemplo

Exemplo: criar e executar uma tarefa, iterar automaticamente até a conclusão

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

Exemplo: ver o estado completo da tarefa (YAML com lista de arquivos e estado de execução)

```sh
x agent job status --job-id auth-fix --yml
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | Listar todas as tarefas com vários formatos e filtros |
| [x agent job status](#x-agent-job-status) | Ver o status detalhado de uma única tarefa (progresso, iterações, arquivos, estado de execução).

Destaque colorido em tty, dados estruturados puros com --yml. |
| [x agent job run](#x-agent-job-run) | Executar tarefa usando configuração de agente padrão, construir o prompt automaticamente e executar. |
| [x agent job stop](#x-agent-job-stop) | Parar o processo em segundo plano da tarefa especificada (o estado é preservado) |
| [x agent job retry](#x-agent-job-retry) | Re-executar uma tarefa existente, preservar descrição/configuração, limpar o estado de execução antigo |
| [x agent job rm](#x-agent-job-rm) | Remover o diretório da tarefa especificada (tarefas em execução devem ser paradas primeiro) |


### x agent job ls

Listar todas as tarefas com vários formatos e filtros


- **Exemplo**:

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

Exemplo: ver tarefas em um diretório personalizado

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Uso**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--job-dir` |  | Especificar o diretório pai das tarefas (padrão ~/.x-cmd/data/agent/job/) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--active` | Mostrar apenas tarefas ativas (com PLAN.md mas sem DONE.md) |
| `--completed` | Mostrar apenas tarefas concluídas (com DONE.md) |
| `--failed` | Mostrar apenas tarefas com falha (ERROR.md presente ou código de saída diferente de 0) |
| `--csv` | Formato CSV (adequado para importação no Excel) |
| `--tsv` | Formato TSV (padrão fora de tty, adequado para pipes) |
| `--yml` | Formato YAML (estruturado, adequado para análise por IA e scripts) |
| `--app` | Modo de aplicativo interativo (padrão em tty, visualizar/excluir selecionáveis) |


### x agent job status

Ver o status detalhado de uma única tarefa (progresso, iterações, arquivos, estado de execução).

Destaque colorido em tty, dados estruturados puros com --yml.



::: tip Descrição dos campos de saída do status:
- job/jobdir: ID da tarefa e caminho completo do diretório
- status: estado da tarefa (active/completed/failed/interrupted/unknown)
- running: se o processo em segundo plano está vivo (via worker isalive)
- progress: percentual de conclusão e progresso do TODO
- iteration: iterações atuais / máximas
- ai: estado da IA, tipo de trabalho, sinal de saída, recomendação
- stats: arquivos modificados, estado dos testes, número de respostas
- time: carimbos de data/hora de criação e atualização
- core_files: lista de arquivos principais (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md etc.)
- response_files: lista de arquivos de resposta de iterações anteriores

--yml campos estáveis: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description valores de status: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Exemplo**:

Exemplo: ver o status da tarefa mais recente (colorido)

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

Exemplo: obter o status e resumir via IA

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

Exemplo: formato otimizado para LLM com guia de leitura e conteúdo do DONE.md

```sh
x agent job status --llms
```

- **Uso**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório da tarefa (argumento posicional, alternativa ao --job-dir) |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--job-dir` |  | Especificar o caminho do diretório da tarefa |
| `--job-id` |  | Especificar o ID da tarefa (mais conveniente, sem caminho completo) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yml` | Forçar saída YAML pura (sem cores, estruturada, adequada para IA) |
| `--llms` | Saída otimizada para LLM (guia de leitura + dados YAML + conteúdo do DONE.md incorporado automaticamente) |


### x agent job run

Executar tarefa usando configuração de agente padrão, construir o prompt automaticamente e executar.



::: tip Alias abreviado: `x agent run` é equivalente a `x agent job run`
Consulte `x agent run --help` para parâmetros e exemplos completos
:::


- **Uso**:

```sh
x agent job run
```

### x agent job stop

Parar o processo em segundo plano da tarefa especificada (o estado é preservado)


- **Exemplo**:

Exemplo: parar a tarefa especificada

```sh
x agent job stop --job-id job-260527_193035
```

Exemplo: parar a primeira tarefa em execução

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Uso**:

```sh
x agent job stop [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--job-id` |  | ID da tarefa a parar |


### x agent job retry

Re-executar uma tarefa existente, preservar descrição/configuração, limpar o estado de execução antigo


- **Exemplo**:

Exemplo: re-executar a tarefa existente my-task

```sh
x agent job retry --job-id my-task
```

Exemplo: re-executar mantendo o plano existente

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Uso**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--job-id` |  | ID da tarefa a re-executar (já deve existir) |
| `--job-dir` |  | Especificar o diretório pai das tarefas |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--keep-plan` | Manter o PLAN.md existente, não regenerar |
| `--max-iterations` | Número máximo de iterações para a re-execução |
| `--harness` | Especificar o harness de IA |


### x agent job rm

Remover o diretório da tarefa especificada (tarefas em execução devem ser paradas primeiro)


- **Exemplo**:

Exemplo: remover a tarefa my-task

```sh
x agent job rm --job-id my-task
```

- **Uso**:

```sh
x agent job rm [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--job-id` |  | ID da tarefa a remover |
| `--job-dir` |  | Especificar o diretório pai das tarefas |
