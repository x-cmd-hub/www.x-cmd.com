---
url: /de/mod/codex/deepseek.md
---
# x codex deepseek

codex starten und mit dem DeepSeek-Modell verbinden.


::: tip
Standardmäßig wird das Modul `x deepseek` zur Konfiguration von Modell und API-Key verwendet. Mit `x deepseek init` können Sie das Modell wechseln oder den API-Key neu konfigurieren.
:::

::: tip
Codex wird ab v0.80.0+ die chat/completions-API verwerfen und unterstützt nur noch die responses-API. Um weiterhin Modelle zu verwenden, die die responses-API nicht unterstützen, führen Sie `x env use codex=v0.80.0` aus, um downzugraden.
:::


## Beispiele

Der API-Key für deepseek wird interaktiv konfiguriert. Diese Konfiguration wird vom codex-Modul genutzt und gleichzeitig auf verschiedene LLM-Anwendungsmodule wie deepseek und claude angewendet.

```sh
x deepseek init
```

Mit einem einzigen Befehl kann der API-Key von DeepSeek direkt konfiguriert werden. Diese Konfiguration wird vom codex-Modul genutzt und außerdem auf weitere LLM-Anwendungsmodule wie DeepSeek und claude ausgeweitet.

```sh
x deepseek --cfg apikey="<your api key>"
```

codex starten und mit dem DeepSeek-Modell verbinden.

```sh
x codex ds
```

## Verwendung

```sh
x codex deepseek|ds
```