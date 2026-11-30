---
url: /de/mod/install/--best.md
---
# x install --best

Die beste Installationsmethode anhand der Priorität automatisch auswählen

## Beispiele

Beste Methode zur Installation von bun automatisch auswählen

```sh
x install --best bun
```

Den besten Installationsbefehl für bun ausgeben, ohne ihn auszuführen

```sh
x install --best --printcmd bun
```

bun mit brew priorisiert installieren, andernfalls xpkg

```sh
x install --best --priority brew,xpkg bun
```

Stapelinstallation mit der besten Methode

```sh
x install --best bun vim
```

## Verwendung

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name(n) der zu installierenden Software |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | Kommagetrennte Prioritätsliste der Werkzeuge (z. B. brew,apt,uv) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--printcmd`, `--dry-run` | Den besten Installationsbefehl ausgeben, ohne ihn auszuführen |
