---
url: /de/mod/claude/openrouter.md
---
# x claude openrouter

claude-code starten und über OpenRouter auf KI-Modelle zugreifen


::: tip
Verwende `x openrouter --cfg apikey="<your api key>"`, um den API-Schlüssel zu konfigurieren und claude-code den Zugriff auf AI-Modelle über OpenRouter zu ermöglichen
:::


## Beispiele

Interaktiv den OpenRouter-API-Schlüssel konfigurieren. Diese Konfiguration wird vom claude-Modul verwendet und mit anderen LLM-Modulen wie openrouter und codex geteilt

```sh
x openrouter init
```

OpenRouter-API-Schlüssel mit einem einzigen Befehl konfigurieren. Diese Konfiguration wird vom claude-Modul verwendet und mit anderen LLM-bezogenen Modulen wie openrouter und codex geteilt

```sh
x openrouter --cfg apikey="<your api key>"
```

claude-code mit KI-Modellen über OpenRouter starten

```sh
x claude or
```

## Verwendung

```sh
x claude openrouter|or
```