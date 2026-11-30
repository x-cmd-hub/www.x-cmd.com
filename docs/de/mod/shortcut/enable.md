---
url: /de/mod/shortcut/enable.md
---
# x shortcut enable

Kurznamen aktivieren

## Beispiele

Den Kurznamen mac aktivieren

```sh
x shortcut enable mac
```

Kurzname m im System darwin aktivieren

```sh
x shortcut enable --platform darwin m
```

Alle Kurznamen aktivieren, deren x-cmd-Feld gleich mac ist

```sh
x shortcut enable --by x-cmd mac
```

Alle Kurznamen in der Kategorie openai aktivieren

```sh
x shortcut enable --by category openai
```

## Verwendung

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--platform` |  | Nur die Kurznamen einer bestimmten Plattform aktivieren |
| `--by` |  | Nach einem angegebenen Feld gesammelt aktivieren |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | Kurznamen aktivieren und setzen (set ausführen, falls nicht gefunden) |


### x shortcut enable --set

Kurznamen aktivieren und setzen (set ausführen, falls nicht gefunden)


- **Verwendung**:

```sh
x shortcut enable --set
```