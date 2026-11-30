---
url: /de/mod/cd/cookbook-2.md
---

# x cd (2) - Rückwärtsnavigation im Verzeichnisbaum

## Interaktive Suche nach übergeordneten Verzeichnissen

Der Befehl `c ...` ist ein Alias für den Befehl `c -b`. Nach der Ausführung von `c ...` stellt **x-cmd** eine interaktive App bereit, in der du alle übergeordneten Verzeichnisse durchsuchen und anspringen kannst.

```sh
c ...
```

![c ...](/de/image/mod/cd.2_1.webp)

Beim Befehl `cd` steht `..` normalerweise für das übergeordnete Verzeichnis. Deshalb verwendet **x-cmd** `...`, um alle übergeordneten Verzeichnisse darzustellen.


## Zurück zu übergeordneten Verzeichnissen, die zum Stichwort passen

Der Befehl `c .../[keyword]` sorgt dafür, dass die geöffnete interaktive App nur übergeordnete Verzeichnisse anzeigt, die zum Stichwort passen.

Wenn die geöffnete interaktive App zum Beispiel nur übergeordnete Verzeichnisse anzeigen soll, deren Pfad die Zeichenfolge "src" enthält:

```sh
c .../src        # Entspricht dem Befehl `c -b src`
```

![c .../src](/de/image/mod/cd.2_2.webp)
