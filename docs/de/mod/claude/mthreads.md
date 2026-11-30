---
url: /de/mod/claude/mthreads.md
---
# x claude mthreads

claude-code starten und mit dem MOORE THREADS-Modell verbinden.


::: tip
Verwenden Sie `x mthreads --cfg apikey="<your api key>"`, um Ihren API-Schlüssel zu konfigurieren, damit claude-code auf das MOORE THREADS-Modell zugreifen kann.
:::


## Beispiele

Der API-Schlüssel für MOORE THREADS wird interaktiv konfiguriert. Diese Konfiguration wird vom claude-Modul verwendet und gleichzeitig auf verschiedene Large Language Model (LLM) Anwendungmodule angewendet, darunter codex.

```sh
x mthreads init
```

Der API-Schlüssel von MOORE THREADS lässt sich mit einem einzigen Befehl direkt konfigurieren. Diese Konfiguration wird dann vom claude-Modul verwendet und zusätzlich auf verschiedene andere LLM-Anwendungsmodule wie codex ausgeweitet

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

claude-code starten und mit dem MOORE THREADS-Modell verbinden.

```sh
x claude mt
```

## Verwendung

```sh
x claude mthreads|mt
```