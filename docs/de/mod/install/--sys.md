---
url: /de/mod/install/--sys.md
---
# x install --sys

Mit dem Systempaketmanager installieren (brew, apt, dnf, apk usw.)

## Beispiele

bun mit dem Systempaketmanager installieren

```sh
x install --sys bun
```

Den Installationsbefehl des Systempaketmanagers für bun ausgeben

```sh
x install --sys --printcmd bun
```

bun direkt über den Systempaketmanager installieren (erfasste Methoden überspringen)

```sh
x install --sys --direct bun
```

## Verwendung

```sh
x install --sys [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der zu installierenden Software |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--direct` | Erfasste Methoden überspringen und direkt den Systempaketmanager zum Installieren verwenden |
| `--printcmd`, `--dry-run` | Den Installationsbefehl des Systempaketmanagers ausgeben, ohne ihn auszuführen |
