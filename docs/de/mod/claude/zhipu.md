---
url: /de/mod/claude/zhipu.md
---
# x claude zhipu

claude-code starten und mit dem zhipu-Modell verbinden.


::: tip
Verwenden Sie `x zhipu --cfg apikey="<your api key>"`, um Ihren API-Schlüssel zu konfigurieren, damit claude-code auf das zhipu-Modell zugreifen kann.
:::


## Beispiele

Der API-Schlüssel für zhipu wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auf verschiedene Large Language Model (LLM) Anwendungmodule angewendet, darunter zhipu und codex.

```sh
x zhipu init
```

Der API-Schlüssel von zhipu lässt sich mit einem einzigen Befehl direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und zusätzlich auf verschiedene andere LLM-Anwendungsmodule wie zhipu und codex ausgeweitet

```sh
x zhipu --cfg apikey="<your api key>"
```

claude-code starten und mit dem zhipu-Modell verbinden.

```sh
x claude zhipu
```

## Verwendung

```sh
x claude zhipu
```