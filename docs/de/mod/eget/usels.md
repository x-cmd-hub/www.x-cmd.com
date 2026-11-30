---
url: /de/mod/eget/usels.md
---
# x eget usels

Alle mit use installierten Einträge auflisten (owner/repo und Binärname), TSV mit Kopfzeile

## Beispiele

Alle Installationsaufzeichnungen auflisten

```sh
x eget usels
```

Installationen zählen (Kopfzeile überspringen)

```sh
x eget usels | tail -n +2 | wc -l
```

Auf ein bestimmtes Repo filtern

```sh
x eget usels | grep ripgrep
```

## Verwendung

```sh
x eget usels
```