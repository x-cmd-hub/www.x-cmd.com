---
url: /de/mod/agent/tdown.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> tdown

Setup-Konfiguration abbauen (teardown), x-cmd-Prompts und skill0-Symlinks entfernen


::: info tdown ist die Kurzform von teardown — es macht die Einrichtung durch setup rückgängig:
1. Entfernt x-cmd-Prompts aus ~/.agents/AGENTS.md, ~/CLAUDE.md, ~/.codex/AGENTS.md, ~/.gemini/GEMINI.md, ~/.config/opencode/AGENTS.md
2. Entfernt skills/skill0-Symlinks unter ~/.agents, ~/.claude, ~/.codex, ~/.config/opencode, ~/.openclaw
3. Entfernt leere skills-Verzeichnisse

Leere Markdown-Dateien bleiben erhalten; von unify erzeugte ~/AGENTS.md und Symlinks bleiben unberührt.
:::


## Beispiele

Beispiel: x-cmd-Agentenkonfiguration entfernen (teardown)

```sh
x agent tdown
```

## Verwendung

```sh
x agent tdown
```