---
url: /pt-pt/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

Desmontar a configuração do setup (teardown), remover os prompts x-cmd e as ligações simbólicas skill0


::: info tdown é a abreviatura de teardown — reverte o que o setup fez:
1. Remove os prompts do x-cmd de ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md
2. Remove as ligações simbólicas skills/skill0 em ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw
3. Remove os diretórios skills vazios

Os ficheiros markdown vazios são mantidos; o ~/AGENTS.md gerado pelo unify e as ligações simbólicas não são afetados.
:::


## Exemplos

Exemplo: remover a configuração do agente x-cmd (teardown)

```sh
x agent tdown
```

## Utilização

```sh
x agent tdown
```