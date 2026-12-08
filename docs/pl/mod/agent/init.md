---
url: /pl/mod/agent/init.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> init

Zainicjuj konfigurację agenta, interaktywnie wybierz i ustaw domyślne narzędzie AI


::: tip Co robi `x agent init`?
Wybiera i konfiguruje domyślne narzędzie AI (np. Claude Code, Codex, Kimi CLI).

Zwykle wykonuje się je raz; później użyj `x agent --cfg`, aby wyświetlić lub zmienić ustawienie domyślne.

Uwaga: init to nie setup.
- init: wybierz domyślne narzędzie AI i zweryfikuj login / klucz API.
- setup: instaluje prompty i skille x-cmd w katalogach narzędzi AI.

Zalecane: najpierw uruchom `x agent init`, a potem `x agent setup`.

Chcesz tymczasowo przełączyć narzędzie bez zmiany ustawień domyślnych? Użyj `x agent --cur set zero_harness=<tool-name>`.
:::

::: tip Obsługiwane narzędzia AI:
- claude / claude-* — Claude Code i jego warianty dla poszczególnych dostawców
- codex — OpenAI Codex
- codex-ds — OpenAI Codex + model DeepSeek
- cursor — Cursor Agent
- gemini-cli — Google Gemini
- opencode — narzędzie open source obsługujące wiele modeli
- kimi-cli — Kimi CLI
:::


## Przykłady

Przykład: zainicjuj konfigurację i interaktywnie wybierz domyślne narzędzie AI (tryb minimalny)

```sh
x agent init
```

Przykład: tryb pełnej konfiguracji, pokaż wszystkie obsługiwane narzędzia AI

```sh
x agent init --full
```

## Użycie

```sh
x agent init
```