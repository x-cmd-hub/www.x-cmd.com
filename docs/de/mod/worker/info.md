---
url: /de/mod/worker/info.md
---
# x worker info

Worker-Details anzeigen


::: tip
Die Ausgabe enthält PID, Startzeit und Status (ongoing/done); praktisch für Skripte, um zu prüfen, ob ein Worker noch läuft
:::


## Verwendung

```sh
x worker info [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben |
| `--name` |  | Worker-Namen angeben |
