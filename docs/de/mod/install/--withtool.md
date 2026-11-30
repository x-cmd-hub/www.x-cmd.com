---
url: /de/mod/install/--withtool.md
---
# x install --withtool

Mit einem angegebenen Paketmanager installieren


::: tip Standardmäßig werden erfasste Installationsmethoden nachgeschlagen. Mit --direct wird übersprungen und der Paketmanager direkt aufgerufen:
x install --withtool brew bun — nachgeschlagene brew-Methode für bun

x install --withtool brew --direct bun — bun direkt über brew installieren
:::


## Beispiele

vim und bun mit brew installieren

```sh
x install --withtool brew vim bun
```

brew-Installationsbefehle für vim und bun ausgeben, ohne sie auszuführen

```sh
x install --withtool brew --printcmd vim bun
```

bun direkt über brew installieren (erfasste Methoden überspringen)

```sh
x install --withtool brew --direct bun
```

## Verwendung

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Paketmanagers (brew, apt, npm, pip, go, cargo, pixi, pkgx usw.) |
| `#2` | Name(n) der zu installierenden Software |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--direct` | Erfasste Methoden überspringen und direkt den Paketmanager zum Installieren verwenden |
| `--printcmd` | Den Installationsbefehl für das angegebene Werkzeug ausgeben, ohne ihn auszuführen |
