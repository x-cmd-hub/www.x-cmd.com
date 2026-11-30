---
url: /de/mod/codex/kimi.md
---
# x codex kimi

codex starten und mit dem kimi-k2-Modell verbinden.


::: tip
Standardmäßig wird das Modul `x moonshot` zur Konfiguration von Modell und API-Key verwendet. Mit `x moonshot init` können Sie das Modell wechseln oder den API-Key neu konfigurieren.
:::

::: tip
Codex wird ab v0.80.0+ die chat/completions-API verwerfen und unterstützt nur noch die responses-API. Um weiterhin Modelle zu verwenden, die die responses-API nicht unterstützen, führen Sie `x env use codex=v0.80.0` aus, um downzugraden.
:::


## Beispiele

Der API-Key für kimi wird interaktiv konfiguriert. Diese Konfiguration wird vom codex-Modul genutzt und gleichzeitig auf verschiedene LLM-Anwendungsmodule wie moonshot und claude angewendet.

```sh
x moonshot --cfg
```

Mit einem einzigen Befehl kann der API-Key von Kimi direkt konfiguriert werden. Diese Konfiguration wird vom codex-Modul genutzt und außerdem auf weitere LLM-Anwendungsmodule wie moonshot und claude ausgeweitet.

```sh
x moonshot --cfg apikey="<your api key>"
```

codex starten und mit dem kimi-k2-Modell verbinden.

```sh
x codex kimi
```

## Verwendung

```sh
x codex kimi
```