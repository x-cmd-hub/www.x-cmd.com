---
url: /pt-br/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

Integra o x-cmd ao Claude, Codex, Cursor, Kimi e outras ferramentas de IA.



Dois modos de operação:
1. request - Chamadas rápidas únicas para perguntas simples
2. job - Execução iterativa de tarefas de longo prazo com planejamento e execução automáticos até a conclusão


::: tip
Na primeira utilização, execute primeiro `x agent setup` para inicializar e depois `x agent --cfg zero_harness=claude` para definir a ferramenta de IA padrão
:::

::: tip Início rápido:
1. `x agent request "Explain this code"` —— Pergunta e resposta única
2. `x agent run "Add unit tests"` —— Iteração automática até a conclusão
3. `x agent run ./agent.md "Fix the bug"` —— Executar com configuração padrão
:::

::: tip Harness é a interface de chamada da ferramenta de IA. Opções populares:
- claude —— Claude Code (o mais completo, recomendado)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + modelo DeepSeek
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— Ferramenta open source multi-modelos

Lista completa na dica de `x agent --cfg`
:::

::: tip Os dados do job são salvos por padrão em `~/.x-cmd/data/agent/job/`, um diretório por tarefa (nomeado por timestamp)
Use `--job-id` para referenciar a mesma tarefa entre comandos, ex.:



`x agent run --job-id mytask ./agent.md "do it"` e depois `x agent job status --job-id mytask`
:::

::: tip `tdown` é a abreviação de `teardown` — desmonta a configuração do agente.
Ele reverte o que `setup` fez: remove os prompts x-cmd e os links simbólicos skill0 instalados pelo `setup`.
:::

::: tip claude-code requer 2.1.41+ para o subcomando `claude auth`
Atualização: `x env use claude-code` ou `npm install -g @anthropic-ai/claude-code`
:::


## Exemplo

Exemplo: inicializar e selecionar a ferramenta de IA padrão

```sh
x agent init
```

Exemplo: configuração inicial da ferramenta de IA

```sh
x agent setup
```

Exemplo: definir Claude como ferramenta padrão

```sh
x agent --cfg zero_harness=claude
```

Exemplo: pergunta e resposta única com IA

```sh
x agent request "Explain this code"
```

Exemplo: criar e executar uma tarefa de longo prazo

```sh
x agent run "Add unit tests"
```

Exemplo: executar uma tarefa padronizada com configuração

```sh
x agent run ./agent.md "Fix the bug"
```

Exemplo: iniciar chat interativo com IA em um workspace

```sh
x agent chat --workspace ./myproject
```

Exemplo: verificar o estado da tarefa (formato YAML)

```sh
x agent job status --job-id mytask --yml
```

Exemplo: analisar o log de sessão do Claude Code e extrair estatísticas de custo e eficiência por turno

```sh
x agent stat parse claude --session-id <uuid>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x agent init](/pt-br/mod/agent/init.md) | Inicializar a configuração do agente, selecionar e definir interativamente a ferramenta de IA padrão |
| [x agent setup](/pt-br/mod/agent/setup.md) | Configurar com um clique todas as principais ferramentas de IA e instalar automaticamente os prompts e skills do x-cmd |
| [x agent tdown](/pt-br/mod/agent/tdown.md) | Desmontar a configuração do setup (teardown), remover os prompts x-cmd e os links simbólicos skill0 |
| [x agent unify](/pt-br/mod/agent/unify.md) | Mesclar as configurações dispersas das ferramentas de IA em um ~/AGENTS.md unificado |
| [x agent request](/pt-br/mod/agent/request.md) | Tarefa de IA simples não interativa de execução única — executa comandos automaticamente, edita arquivos e sai após processar o prompt |
| [x agent chat](/pt-br/mod/agent/chat.md) | Iniciar conversa interativa com IA com reutilização de sessão e vinculação de workspace |
| [x agent --cfg](/pt-br/mod/agent/--cfg.md) | Configuração persistente (gravada em arquivo, válida entre sessões de shell) |
| [x agent --cur](/pt-br/mod/agent/--cur.md) | Configuração temporária (apenas para a sessão de shell atual, não gravada em arquivo) |
| [x agent run](/pt-br/mod/agent/run.md) | [Alias de atalho] Equivalente a `x agent job run`, executa tarefa com configuração de agente padrão |
| [x agent isready](/pt-br/mod/agent/isready.md) | Verificar se o agente concluiu a inicialização |
| [x agent job](/pt-br/mod/agent/job.md) | Gerenciar tarefas iterativas de longo prazo (criar, executar, monitorar, parar) |
| [x agent stat](/pt-br/mod/agent/stat.md) | [Experimental] Extrai estatísticas de custo e eficiência por turno dos logs de sessão de agentes de IA |
| [x agent classify](/pt-br/mod/agent/classify.md) | Classifica o conteúdo em categorias predefinidas com um LLM (--category define as candidatas, o `-` posicional lê de stdin) |
