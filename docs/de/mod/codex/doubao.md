---
url: /de/mod/codex/doubao.md
---
# x codex doubao

codex starten und mit dem doubao-Modell verbinden.


::: tip
Standardmäßig wird das Modul `x doubao` zur Konfiguration von Modell und Coding-Plan-API-Key verwendet. Mit `x doubao init` können Sie das Modell wechseln oder den API-Key neu konfigurieren.
:::

::: tip
Alternativ können Sie `export DOUBAO_API_KEY="<your api key>"` verwenden, um den Coding-Plan-API-Key zu konfigurieren, damit codex auf das doubao-Modell zugreifen kann.
:::


## Beispiele

Der Coding-Plan-API-Key für doubao wird interaktiv konfiguriert. Diese Konfiguration wird vom codex-Modul genutzt und gleichzeitig auf verschiedene LLM-Anwendungsmodule wie doubao und claude angewendet.

```sh
x doubao init
```

Mit einem einzigen Befehl kann der Coding-Plan-API-Key von doubao direkt konfiguriert werden. Diese Konfiguration wird vom codex-Modul genutzt und außerdem auf weitere LLM-Anwendungsmodule wie doubao und claude ausgeweitet.

```sh
x doubao --cfg codingapikey="<your api key>"
```

codex starten und mit dem doubao-Modell verbinden.

```sh
x codex doubao
```

## Verwendung

```sh
x codex doubao
```