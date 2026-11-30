---
url: /de/mod/tailer/run.md
---
# x tailer run

Nachrichten-Queue-Listener starten, Nachrichten kontinuierlich lesen und verarbeiten

## Verwendung

```sh
x tailer run [OPTIONS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zum Nachrichten-Queue-Ordner |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--gc` |  | Garbage-Collection-Schwelle, Warteschlangendatei wird nach so vielen verarbeiteten Nachrichten rotiert |
