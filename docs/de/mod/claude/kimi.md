---
url: /de/mod/claude/kimi.md
---
# x claude kimi

claude-code starten und mit dem Kimi-Code-Modell verbinden.


::: tip
Mit `x kimi --cfg apikey="<your api key>"` wird der API-Schlüssel konfiguriert, sodass claude-code auf das kimi-Codemodell zugreifen kann.
:::


## Beispiele

Der API-Schlüssel für kimi wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auf verschiedene LLM-Anwendungsmodule angewendet, darunter moonshot und codex.

```sh
x kimi init
```

Mit einem einzigen Befehl lässt sich der API-Schlüssel von Kimi direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und außerdem auf verschiedene andere LLM-Anwendungsmodule wie moonshot und codex ausgeweitet.

```sh
x kimi --cfg apikey="<your api key>"
```

claude-code starten und mit dem Kimi-Code-Modell verbinden.

```sh
x claude kimi
```

## Verwendung

```sh
x claude kimi
```