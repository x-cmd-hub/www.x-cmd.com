---
url: /de/mod/claude/deepseek.md
---
# x claude deepseek

claude-code starten und mit dem DeepSeek-Modell verbinden.


::: tip
Verwenden Sie `x deepseek --cfg apikey="<your api key>"`, um Ihren API-Schlüssel zu konfigurieren, damit claude-code auf das DeepSeek-Modell zugreifen kann.
:::


## Beispiele

Der API-Schlüssel für deepseek wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auf verschiedene Large Language Model (LLM) Anwendungmodule angewendet, darunter deepseek und codex.

```sh
x deepseek init
```

Der API-Schlüssel von DeepSeek lässt sich mit einem einzigen Befehl direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und zusätzlich auf verschiedene andere LLM-Anwendungsmodule wie deepseek und codex ausgeweitet

```sh
x deepseek --cfg apikey="<your api key>"
```

claude-code starten und mit dem DeepSeek-Modell verbinden.

```sh
x claude ds
```

## Verwendung

```sh
x claude deepseek|ds
```