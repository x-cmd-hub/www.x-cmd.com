---
url: /de/mod/claude/moonshot.md
---
# x claude moonshot

claude-code starten und mit dem Moonshot AI-Modell verbinden.


::: tip
Nutze `x moonshot --cfg apikey="<your api key>"`, um deinen API-Schlüssel zu konfigurieren, damit claude-code auf das Moonshot AI-Modell zugreifen kann
:::


## Beispiele

Der API-Schlüssel für Moonshot wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auch auf verschiedene Module für Large-Language-Modelle (LLM) angewendet, darunter moonshot und codex.

```sh
x moonshot init
```

Der API-Schlüssel von Moonshot lässt sich mit einem einzigen Befehl direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und außerdem auf verschiedene andere LLM-Anwendungsmodule wie moonshot und codex ausgeweitet.

```sh
x moonshot --cfg apikey="<your api key>"
```

claude-code starten und mit dem Moonshot AI-Modell verbinden.

```sh
x claude moonshot
```

## Verwendung

```sh
x claude moonshot
```