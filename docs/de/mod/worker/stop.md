---
url: /de/mod/worker/stop.md
---
# x worker stop

Den angegebenen Worker-Prozess beenden und seine Statusdatei entfernen


::: tip
Prozess hängt? --timeout erhöhen (Standard 3s); nach dem Timeout wird SIGKILL ausgelöst. Logs und cmd-Dateien bleiben erhalten
:::


## Verwendung

```sh
x worker stop [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben |
| `--name` |  | Worker-Namen angeben |
| `--timeout` |  | Sekunden, die vor dem erzwungenen SIGKILL auf SIGTERM gewartet wird |
