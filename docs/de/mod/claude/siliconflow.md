---
url: /de/mod/claude/siliconflow.md
---
# x claude siliconflow

claude-code starten und mit dem SiliconCloud-API-Modell verbinden.


::: tip
Mit `x siliconflow --cfg apikey="<your api key>"` wird der API-Schlüssel konfiguriert, sodass claude-code auf das SiliconCloud-API-Modell zugreifen kann.
:::


## Beispiele

Der API-Schlüssel für siliconflow wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auf verschiedene LLM-Anwendungsmodule angewendet, darunter siliconflow und codex.

```sh
x siliconflow init
```

Mit einem einzigen Befehl lässt sich der API-Schlüssel von siliconflow direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und außerdem auf verschiedene andere LLM-Anwendungsmodule wie siliconflow und codex ausgeweitet.

```sh
x siliconflow --cfg apikey="<your api key>"
```

claude-code starten und mit dem SiliconCloud-API-Modell verbinden.

```sh
x claude sili
```

## Verwendung

```sh
x claude siliconflow|sili
```