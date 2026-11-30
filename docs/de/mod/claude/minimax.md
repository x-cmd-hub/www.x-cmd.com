---
url: /de/mod/claude/minimax.md
---
# x claude minimax

claude-code starten und mit dem MiniMax-Modell verbinden.


::: tip
Mit `x minimax --cfg apikey="<your api key>"` wird der API-Schlüssel konfiguriert, sodass claude-code auf das MiniMax-Modell zugreifen kann.
:::


## Beispiele

Der API-Schlüssel für MiniMax wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auf verschiedene LLM-Anwendungsmodule angewendet, darunter codex.

```sh
x minimax init
```

Mit einem einzigen Befehl lässt sich der API-Schlüssel von MiniMax direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und außerdem auf verschiedene andere LLM-Anwendungsmodule wie codex ausgeweitet.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

claude-code starten und mit dem MiniMax-Modell verbinden.

```sh
x claude mm
```

## Verwendung

```sh
x claude minimax|mm
```