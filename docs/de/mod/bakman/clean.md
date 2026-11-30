---
url: /de/mod/bakman/clean.md
---
# x bakman clean

Alte Sicherungen bereinigen und die N neuesten behalten

## Beispiele

Beispiel: die 5 neuesten Sicherungen behalten (Standard)

```sh
x bakman clean /path/to/config.json
```

Beispiel: benutzerdefiniert die 10 neuesten Sicherungen behalten

```sh
x bakman clean /path/to/config.json 10
```

## Verwendung

```sh
x bakman clean <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Dateipfad, für den Sicherungen bereinigt werden |
| `#2` | Anzahl der beizubehaltenden Sicherungen (Standard: 5) |
