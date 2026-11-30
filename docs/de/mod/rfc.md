---
url: /de/mod/rfc.md
---
# x rfc

RFC-Dokumente decken ein breites Spektrum an Internetprotokollen, Verfahren, Prozessen und Konzepten ab und bilden die wichtigste Sammlung von Dokumenten für Internetstandards und -praktiken.

## Beispiele

Die Standardausgabe beim Pipen ist TSV — direkt in grep/awk/etc. weiterleiten

```sh
x rfc ls
```

CSV für den Import nach Excel/pandas ausgeben

```sh
x rfc ls --csv
```

RFC-Dokumente in einer interaktiven TUI durchsuchen

```sh
x rfc ls --app
```

Inhalt des RFC-1003-Dokuments anzeigen

```sh
x rfc txt 1003
```

csv auf der RFC-Website suchen

```sh
x rfc : csv
```

KI-gestützte Suche nach dem HTTP-Protokoll

```sh
x rfc :: http protocol
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x rfc ls](/de/mod/rfc/ls.md) | Alle RFC-Dokumente auflisten |
| [x rfc txt](/de/mod/rfc/txt.md) | RFC-Dokumentation ansehen |
| [x rfc ddgo](/de/mod/rfc/ddgo.md) | Die RFC-Website nach den angegebenen Inhalten durchsuchen |
| [x rfc ddgoai](/de/mod/rfc/ddgoai.md) | Nach bestimmtem Inhalt auf der RFC-Website suchen und ihn mit KI zusammenfassen |
