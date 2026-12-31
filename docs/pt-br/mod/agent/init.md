---
url: /pt-br/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

Inicializar a configuração do agente, selecionar e definir interativamente a ferramenta de IA padrão


::: tip O que faz `x agent init`?
Ele escolhe e configura sua ferramenta de IA padrão (ex.: Claude Code, Codex, Kimi CLI).

Normalmente você o executa uma vez; use `x agent --cfg` para ver ou alterar o padrão depois.

Observação: init não é setup.
- init: escolha sua ferramenta de IA padrão e verifique login / chave de API.
- setup: instala os prompts e skills do x-cmd nos diretórios das ferramentas de IA.

Recomendado: execute primeiro `x agent init` e depois `x agent setup`.

Quer mudar de ferramenta temporariamente sem alterar os padrões? Use `x agent --cur set zero_harness=<tool-name>`.
:::

::: tip Ferramentas de IA compatíveis:
- claude / claude-* — Claude Code e suas variantes por provedor
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + modelo DeepSeek
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — ferramenta open source multi-modelos
- kimi-cli — Kimi CLI
:::


## Exemplo

Exemplo: inicializar a configuração e selecionar interativamente a ferramenta de IA padrão (modo mínimo)

```sh
x agent init
```

Exemplo: modo de configuração completa, mostrar todas as ferramentas de IA compatíveis

```sh
x agent init --full
```

## Uso

```sh
x agent init
```