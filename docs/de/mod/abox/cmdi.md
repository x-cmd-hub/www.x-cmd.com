---
url: /de/mod/abox/cmdi.md
---
# x abox cmdi

Befehl im Container ausführen (interaktiv)


::: tip Führt den Befehl im angegebenen Container interaktiv mit zugewiesenem TTY aus.
Wird kein Befehl angegeben, wird standardmäßig bash verwendet.

Wird kein Containername angegeben, wird standardmäßig der Container "abox-0" verwendet.
:::


## Beispiele

Interaktive bash im Container mybox starten

```sh
x abox cmdi -n mybox bash
```

Interaktive bash als Root im Standard-Container starten

```sh
x abox cmdi -r bash
```

## Verwendung

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Auszuführender Befehl |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Containername |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-r`, `--root` | Befehl als Root-Benutzer ausführen |
