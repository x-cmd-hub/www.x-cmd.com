---
url: /de/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

Agent-Konfiguration initialisieren, Standard-KI-Tool interaktiv auswählen und festlegen


::: tip Wozu dient `x agent init`?
Es wählt und konfiguriert Ihr Standard-KI-Tool (z. B. Claude Code, Codex, Kimi CLI).

Normalerweise führen Sie es einmal aus; verwenden Sie später `x agent --cfg`, um den Standard anzuzeigen oder zu ändern.

Hinweis: init ist nicht setup.
- init: wählt Ihr Standard-KI-Tool und prüft Login / API-Schlüssel.
- setup: installiert x-cmd-Prompts und Skills in die AI-Tool-Verzeichnisse.

Empfohlen: führen Sie zuerst `x agent init` und dann `x agent setup` aus.

Möchten Sie vorübergehend wechseln, ohne die Standards zu ändern? Verwenden Sie `x agent --cur set zero_harness=<tool-name>`.
:::

::: tip Unterstützte KI-Tools:
- claude / claude-* — Claude Code und Varianten je nach Anbieter
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + DeepSeek-Modell
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — Open-Source-Tool mit mehreren Modellen
- kimi-cli — Kimi CLI
:::


## Beispiele

Beispiel: Konfiguration initialisieren und Standard-KI-Tool interaktiv auswählen (Minimalmodus)

```sh
x agent init
```

Beispiel: Vollständiger Konfigurationsmodus, alle unterstützten KI-Tools anzeigen

```sh
x agent init --full
```

## Verwendung

```sh
x agent init
```