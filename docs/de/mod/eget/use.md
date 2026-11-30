---
url: /de/mod/eget/use.md
---
# x eget use

Binärdatei nach ~/.local/bin installieren


::: tip
Kein vorheriges snap nötig — Downloads und Installation erfolgen automatisch. Verwendet den snap-Cache, sofern verfügbar.
:::


## Beispiele

Installation mit bloßem Namen (wird automatisch zu jqlang/jq aufgelöst)

```sh
x eget use jq
```

Installation über owner/repo

```sh
x eget use BurntSushi/ripgrep
```

Eine bestimmte Version installieren

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

In ein benutzerdefiniertes Verzeichnis installieren

```sh
x eget use --to /usr/local/bin cli/cli
```

Vorhandene Binärdatei überschreiben

```sh
x eget use --force fzf
```

## Verwendung

```sh
x eget use [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--to` |  | Zielverzeichnis (Standard ~/.local/bin) |
| `-t`, `--tag` |  | Release-Versions-Tag angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--force` | Vorhandene Datei überschreiben |
