---
url: /pt-pt/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

Inicializar a configuração do agente, selecionar e definir interativamente a ferramenta de IA predefinida


::: tip O que faz `x agent init`?
Escolhe e configura a tua ferramenta de IA predefinida (ex.: Claude Code, Codex, Kimi CLI).

Normalmente executa-lo uma vez; usa `x agent --cfg` para ver ou alterar a predefinição depois.

Nota: init não é setup.
- init: escolhe a tua ferramenta de IA predefinida e verifica o login / chave de API.
- setup: instala os prompts e skills do x-cmd nos diretórios das ferramentas de IA.

Recomendado: executa primeiro `x agent init` e depois `x agent setup`.

Queres mudar de ferramenta temporariamente sem alterar as predefinições? Usa `x agent --cur set zero_harness=<tool-name>`.
:::

::: tip Ferramentas de IA compatíveis:
- claude / claude-* — Claude Code e as suas variantes por provider
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + modelo DeepSeek
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — ferramenta open source multimodelos
- kimi-cli — Kimi CLI
:::


## Exemplos

Exemplo: inicializar a configuração e selecionar interativamente a ferramenta de IA predefinida (modo mínimo)

```sh
x agent init
```

Exemplo: modo de configuração completa, mostrar todas as ferramentas de IA compatíveis

```sh
x agent init --full
```

## Utilização

```sh
x agent init
```