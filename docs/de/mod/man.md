---
url: /de/mod/man.md
---
# x man

Ein erweiterter man-Befehl zum interaktiven Durchsuchen und Suchen von man-Seiten, mit tldr-Kurzreferenz und Erklärung der Befehlszeile

## Beispiele

Beispiel: Alle man-Seiten interaktiv mit fzf durchsuchen

```sh
x man
```

Beispiel: man-Seite für den Befehl ssh anzeigen

```sh
x man ssh
```

Beispiel: tldr-Kurzreferenz für ssh anzeigen

```sh
x man :ssh
```

Beispiel: man-Seiten durchsuchen, die 'disk' enthalten

```sh
x man -k disk
```

Beispiel: man-Seiten mit fzf auflisten und auswählen

```sh
x man --fzf
```

Beispiel: Optionen des tar-Befehls mit mankier erklären

```sh
x man --explain "tar -czvf"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x man -k](/de/mod/man/-k.md) | Schlüsselwort in man-Seiten finden |
| [x man --explain](/de/mod/man/--explain.md) | Befehle mit mankier erklären |
| [x man --fzf](/de/mod/man/--fzf.md) | Alle man-Seiten auf dem aktuellen System mit fzf auflisten |
