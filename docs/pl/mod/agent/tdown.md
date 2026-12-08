---
url: /pl/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

Zdemontuj konfigurację setup (teardown), usuń prompty x-cmd i dowiązania symboliczne skill0


::: info tdown to skrót od teardown — cofa to, co zrobił setup:
1. Usuwa monity x-cmd z ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md
2. Usuwa dowiązania symboliczne skills/skill0 w ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw
3. Usuwa puste katalogi skills

Puste pliki markdown są zachowywane; ~/AGENTS.md wygenerowany przez unify i dowiązania symboliczne nie są zmieniane.
:::


## Przykłady

Przykład: usuń konfigurację agenta x-cmd (teardown)

```sh
x agent tdown
```

## Użycie

```sh
x agent tdown
```