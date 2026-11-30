---
url: /de/mod/codex/zhipu.md
---
# x codex zhipu

codex starten und mit dem zhipu-Modell verbinden.


::: tip
Standardmäßig wird das Modul `x zhipu` zur Konfiguration von Modell und API-Key verwendet. Mit `x zhipu init` können Sie das Modell wechseln oder den API-Key neu konfigurieren.
:::

::: tip
Codex wird ab v0.80.0+ die chat/completions-API verwerfen und unterstützt nur noch die responses-API. Um weiterhin Modelle zu verwenden, die die responses-API nicht unterstützen, führen Sie `x env use codex=v0.80.0` aus, um downzugraden.
:::


## Beispiele

Der API-Key für zhipu wird interaktiv konfiguriert. Diese Konfiguration wird vom codex-Modul genutzt und gleichzeitig auf verschiedene LLM-Anwendungsmodule wie zhipu und claude angewendet.

```sh
x zhipu --cfg
```

Mit einem einzigen Befehl kann der API-Key von zhipu direkt konfiguriert werden. Diese Konfiguration wird vom codex-Modul genutzt und außerdem auf weitere LLM-Anwendungsmodule wie zhipu und claude ausgeweitet.

```sh
x zhipu --cfg apikey="<your api key>"
```

codex starten und mit dem zhipu-Modell verbinden.

```sh
x codex zhipu
```

## Verwendung

```sh
x codex zhipu|glm
```