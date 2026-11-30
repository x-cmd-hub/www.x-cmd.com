---
url: /de/mod/abox/cmd.md
---
# x abox cmd

Befehl im Container ausführen (nicht interaktiv)


::: tip Führt den Befehl im angegebenen Container aus, ohne ein TTY zuzuweisen.
Wird kein Befehl angegeben, wird standardmäßig bash verwendet.

Wird kein Containername angegeben, wird standardmäßig der Container "abox-0" verwendet.
:::


## Beispiele

ls -la im Container mybox ausführen

```sh
x abox cmd -n mybox ls -la
```

apt update als Root im Standard-Container ausführen

```sh
x abox cmd -r apt update
```

## Verwendung

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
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
