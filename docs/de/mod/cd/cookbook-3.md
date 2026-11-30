---
url: /de/mod/cd/cookbook-3.md
---

# x cd (3) - Abkürzungen und Vorwärtsnavigation

## Verzeichnisse über abgekürzte Pfade erkunden

Der Befehl `c` unterstützt die Suche nach Verzeichnissen über abgekürzte Pfade und das direkte Anspringen.

Nehmen wir als Beispiel den Befehl `c /u/b`. Zuerst wird geprüft, ob das Verzeichnis `/u/b` existiert. Wenn ja, wechselt der Befehl sofort dorthin; andernfalls kannst du wählen, das Verzeichnis `/u/b` anzulegen oder nach ähnlichen Verzeichnissen zu suchen (z. B. `/usr/bin`, `/Users/bun`).

```sh
c /u/b
```

Wenn mehrere ähnliche Verzeichnisse existieren, stellt **x-cmd** eine interaktive App bereit, in der du weiter suchen und zum gewünschten Verzeichnis springen kannst.

## Vorwärtsnavigation durch Unterverzeichnisse

Nach der Ausführung von `c -f` stellt **x-cmd** eine interaktive App bereit, in der du alle Unterverzeichnisse durchsuchen und anspringen kannst.

```sh
c -f
```

Der Befehl `c -f [keyword]` sorgt dafür, dass die geöffnete interaktive App nur Unterverzeichnisse anzeigt, die zum Stichwort passen.

Wenn die geöffnete interaktive App zum Beispiel nur Unterverzeichnisse anzeigen soll, deren Pfad die Zeichenfolge "theme" enthält:

```sh
c -f theme
```
