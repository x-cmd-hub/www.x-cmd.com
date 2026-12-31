---
url: /pt-br/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

Desmontar a configuração do setup (teardown), remover os prompts x-cmd e os links simbólicos skill0


::: info tdown é a abreviação de teardown — reverte o que o setup fez:
1. Remove os prompts do x-cmd de ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md
2. Remove os links simbólicos skills/skill0 em ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw
3. Remove diretórios skills vazios

Arquivos markdown vazios são mantidos; ~/AGENTS.md gerado pelo unify e os links simbólicos não são afetados.
:::


## Exemplo

Exemplo: remover a configuração do agente x-cmd (teardown)

```sh
x agent tdown
```

## Uso

```sh
x agent tdown
```