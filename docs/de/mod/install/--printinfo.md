---
url: /de/mod/install/--printinfo.md
---
# x install --printinfo

Detaillierte Informationen und alle Installationsmethoden für eine Software ausgeben (ohne Ausführung)

## Beispiele

Detaillierte Informationen und alle Installationsmethoden für bun ausgeben

```sh
x install --printinfo bun
```

Detaillierte Informationen zu bun und alle Methoden im JSON-Format ausgeben

```sh
x install --printinfo --json bun
```

## Verwendung

```sh
x install --printinfo|--cat [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der abzufragenden Software |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Ausgabe im JSON-Format (für KI-Agenten) |
| `--yml` | Ausgabe im YAML-Format |
