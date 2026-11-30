---
url: /de/mod/shortcut/unset.md
---
# x shortcut unset

Einen Kurznamen löschen

## Beispiele

Den Kurznamen mac löschen

```sh
x shortcut unset mac
```

Den Kurznamen m auf dem System darwin löschen

```sh
x shortcut unset --platform darwin m
```

Alle Kurznamen löschen, deren x-cmd-Feld gleich mac ist

```sh
x shortcut unset --by x-cmd mac
```

Alle Kurznamen löschen, die auf `ls -lah` zeigen

```sh
x shortcut unset --by cmd 'ls -lah'
```

Alle Kurznamen in der Kategorie openai löschen

```sh
x shortcut unset --by category openai
```

## Verwendung

```sh
x shortcut unset [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--platform` |  | Nur die Kurznamen-Konfiguration einer bestimmten Plattform löschen |
| `--by` |  | Nach einem angegebenen Feld suchen und löschen |
