---
url: /de/mod/shortcut/disable.md
---
# x shortcut disable

Kurznamen deaktivieren

## Beispiele

Den Kurznamen mac deaktivieren

```sh
x shortcut disable mac
```

Kurzname m im System darwin deaktivieren

```sh
x shortcut disable --platform darwin m
```

Kurznamen deaktivieren, deren word-Feld gleich m ist

```sh
x shortcut disable --by word m
```

Alle Kurznamen deaktivieren, deren x-cmd-Feld gleich mac ist

```sh
x shortcut disable --by x-cmd mac
```

Alle Kurznamen deaktivieren, die auf `ls -lah` zeigen

```sh
x shortcut disable --by cmd 'ls -lah'
```

Alle Kurznamen in der Kategorie openai deaktivieren

```sh
x shortcut disable --by category openai
```

## Verwendung

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--platform` |  | Nur die Kurznamen einer bestimmten Plattform deaktivieren |
| `--by` |  | Nach einem angegebenen Feld gesammelt deaktivieren |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | Kurznamen deaktivieren und setzen (set ausführen, falls nicht gefunden) |


### x shortcut disable --set

Kurznamen deaktivieren und setzen (set ausführen, falls nicht gefunden)


- **Verwendung**:

```sh
x shortcut disable --set
```