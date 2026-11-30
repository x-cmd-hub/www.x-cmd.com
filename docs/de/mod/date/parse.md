---
url: /de/mod/date/parse.md
---
# x date parse

Eine formatierte Zeitzeichenkette in einen Epoch-Zeitstempel parsen (Standard fmt='%Y-%m-%dT%H:%M:%S%z', ohne Offset wird die Systemzeitzone verwendet)

## Verwendung

```sh
x date parse <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeichenkette (erforderlich) |
| `#2` | Benutzerdefiniertes fmt-Format, optional; unterstützt %Y %y %m %d %H %M %S %z %:z %% |
