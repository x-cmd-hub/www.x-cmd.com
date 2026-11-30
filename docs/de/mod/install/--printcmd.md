---
url: /de/mod/install/--printcmd.md
---
# x install --printcmd

Nur die Installationsbefehle für eine Software ausgeben (ohne Ausführung)

## Beispiele

Installationsbefehle für bun ausgeben

```sh
x install --printcmd bun
```

Installationsbefehle für bun im JSON-Format ausgeben

```sh
x install --printcmd --json bun
```

## Verwendung

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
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
