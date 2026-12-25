---
url: /pt-pt/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

Integra o x-cmd no Claude, Codex, Cursor, Kimi e outras ferramentas de IA.



Dois modos de funcionamento:
1. request - Chamadas rápidas únicas para perguntas simples
2. job - Execução iterativa de tarefas de longo prazo com planeamento e execução automáticos até à conclusão


::: tip
Na primeira utilização, executa primeiro `x agent setup` para inicializar e depois `x agent --cfg zero_harness=claude` para definir a ferramenta de IA predefinida
:::

::: tip Início rápido:
1. `x agent request "Explain this code"` —— Pergunta e resposta única
2. `x agent run "Add unit tests"` —— Iteração automática até à conclusão
3. `x agent run ./agent.md "Fix the bug"` —— Executar com configuração predefinida
:::

::: tip Harness é a interface de chamada da ferramenta de IA. Opções populares:
- claude —— Claude Code (o mais completo, recomendado)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + modelo DeepSeek
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— Ferramenta open source multimodelos

Lista completa na sugestão de `x agent --cfg`
:::

::: tip Os dados do job são guardados por predefinição em `~/.x-cmd/data/agent/job/`, um diretório por tarefa (com o nome do timestamp)
Usa `--job-id` para referenciar a mesma tarefa entre comandos, ex.:



`x agent run --job-id mytask ./agent.md "do it"` e depois `x agent job status --job-id mytask`
:::

::: tip `tdown` é a abreviatura de `teardown` — desmonta a configuração do agente.
Reverte o que `setup` fez: remove os prompts x-cmd e as ligações simbólicas skill0 instaladas pelo `setup`.
:::

::: tip claude-code requer 2.1.41+ para o subcomando `claude auth`
Atualização: `x env use claude-code` ou `npm install -g @anthropic-ai/claude-code`
:::


## Exemplos

Exemplo: inicializar e selecionar a ferramenta de IA predefinida

```sh
x agent init
```

Exemplo: configuração inicial da ferramenta de IA

```sh
x agent setup
```

Exemplo: definir Claude como ferramenta predefinida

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

Exemplo: executar uma tarefa normalizada com configuração

```sh
x agent run ./agent.md "Fix the bug"
```

Exemplo: iniciar chat interativo com IA num workspace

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x agent init](/pt-pt/mod/agent/init.md) | Inicializar a configuração do agente, selecionar e definir interativamente a ferramenta de IA predefinida |
| [x agent setup](/pt-pt/mod/agent/setup.md) | Configurar com um clique todas as principais ferramentas de IA e instalar automaticamente os prompts e skills do x-cmd |
| [x agent tdown](/pt-pt/mod/agent/tdown.md) | Desmontar a configuração do setup (teardown), remover os prompts x-cmd e as ligações simbólicas skill0 |
| [x agent unify](/pt-pt/mod/agent/unify.md) | Unir as configurações dispersas das ferramentas de IA num ~/AGENTS.md unificado |
| [x agent request](/pt-pt/mod/agent/request.md) | Tarefa de IA simples não interativa de execução única — executa comandos automaticamente, edita ficheiros e sai após processar o prompt |
| [x agent chat](/pt-pt/mod/agent/chat.md) | Iniciar conversa interativa com IA com reutilização de sessão e associação de workspace |
| [x agent --cfg](/pt-pt/mod/agent/--cfg.md) | Configuração persistente (gravada em ficheiro, válida entre sessões de shell) |
| [x agent --cur](/pt-pt/mod/agent/--cur.md) | Configuração temporária (apenas para a sessão de shell atual, não gravada em ficheiro) |
| [x agent run](/pt-pt/mod/agent/run.md) | [Alias de atalho] Equivalente a `x agent job run`, executa uma tarefa com configuração de agente predefinida |
| [x agent isready](/pt-pt/mod/agent/isready.md) | Verificar se o agente concluiu a inicialização |
| [x agent job](/pt-pt/mod/agent/job.md) | Gerir tarefas iterativas de longo prazo (criar, executar, monitorizar, parar) |
| [x agent stat](/pt-pt/mod/agent/stat.md) | [Experimental] Extrai estatísticas de custo e eficiência por turno dos logs de sessão de agentes de IA |
| [x agent classify](/pt-pt/mod/agent/classify.md) | Classifica o conteúdo em categorias predefinidas com um LLM (--category define as candidatas, o `-` posicional lê do stdin) |
