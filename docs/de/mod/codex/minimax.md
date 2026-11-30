---
url: /de/mod/codex/minimax.md
---
# x codex minimax

codex starten und mit dem MiniMax-Modell verbinden.


::: tip
Standardmäßig wird das Modul `x minimax` zur Konfiguration von Modell und API-Key verwendet. Mit `x minimax init` können Sie das Modell wechseln oder den API-Key neu konfigurieren.
:::

::: tip
Verbindung über den Responses-Endpunkt des MiniMax Token Plan. Ein MiniMax-Token-Plan-Abonnement und dessen API-Key sind erforderlich.
:::


## Beispiele

Der API-Key für MiniMax wird interaktiv konfiguriert. Diese Konfiguration wird vom codex-Modul genutzt und gleichzeitig auf verschiedene LLM-Anwendungsmodule wie MiniMax und claude angewendet.

```sh
x minimax init
```

Mit einem einzigen Befehl kann der API-Key von MiniMax direkt konfiguriert werden. Diese Konfiguration wird vom codex-Modul genutzt und außerdem auf weitere LLM-Anwendungsmodule wie MiniMax und claude ausgeweitet.

```sh
x minimax --cfg apikey="<your api key>"
```

codex starten und mit dem MiniMax-Modell verbinden.

```sh
x codex minimax
```

## Verwendung

```sh
x codex minimax|mm
```