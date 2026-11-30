---
url: /de/mod/path.md
---
# x path

Kommandozeilenwerkzeug zur Verwaltung der PATH-Variable

## Beispiele

Beispiel: Mit der interaktiven App PATH-Verzeichnisse anzeigen

```sh
x path
```

Beispiel: Verzeichnis an den Anfang von PATH stellen

```sh
x path unshift /usr/bin
```

Beispiel: Verzeichnis ans Ende von PATH stellen

```sh
x path push /usr/local/bin
```

Beispiel: Doppelte Verzeichnisse aus PATH entfernen

```sh
x path uniq
```

Beispiel: Verzeichnis /bin aus PATH entfernen

```sh
x path rm /bin
```

Beispiel: letztes Verzeichnis aus PATH entfernen

```sh
x path pop
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x path ls](/de/mod/path/ls.md) | Die durch die PATH-Variable eingeführten Verzeichnisse auflisten |
| [x path unshift](/de/mod/path/unshift.md) | Ein neues Verzeichnis an den Anfang der PATH-Variable stellen |
| [x path push](/de/mod/path/push.md) | Ein neues Verzeichnis ans Ende der PATH-Variable stellen |
| [x path uniq](/de/mod/path/uniq.md) | Doppelte Verzeichnisse in der PATH-Variable entfernen |
| [x path pop](/de/mod/path/pop.md) | Das letzte Verzeichnis aus der PATH-Variable entfernen |
| [x path rm](/de/mod/path/rm.md) | Das durch die PATH-Variable eingeführte Verzeichnis entfernen |
