---
url: /de/mod/cd/cookbook-1.md
---

# x cd (1) - Verzeichnisverlauf

## Verzeichnisverlauf interaktiv durchsuchen

Führst du den Befehl `x cd` aus, stellt **x-cmd** eine interaktive App bereit, in der du Verzeichnisse aus dem Verlauf durchsuchen und zu ihnen navigieren kannst.

```sh
x cd
```

Zusätzlich bietet `x cd` den Befehl `c` als Kurzform an. Beispielsweise ist `c <dir>` gleichwertig zu `x cd <dir>`.

## Verzeichnisse im Verlauf nach Stichwort filtern

Der Befehl `c ,[keyword]` sorgt dafür, dass die interaktive App nur Verzeichnisse aus dem Verlauf anzeigt, die zum Stichwort passen.

Wenn die interaktive App zum Beispiel nur Verzeichnisse anzeigen soll, deren Pfad die Zeichenfolge "src" enthält:

```sh
c ,src           # Entspricht dem Befehl `x cd ,src`
```

::: tip Schnellsprung
Wenn nur ein Verzeichnis zum Stichwortfilter passt, wechselt der Befehl direkt dorthin, statt eine interaktive App zu öffnen.
:::

## Die gewohnte Nutzung des `cd`-Befehls beibehalten

Der Befehl `c` übernimmt die gewohnte Nutzung des `cd`-Befehls. Der Umstieg von `cd` auf `c` bedeutet für dich keine zusätzliche Umgewöhnung.

::::ul
:::li `c ..` - Zum übergeordneten Verzeichnis springen
:::li `c -` - Zum vorherigen Verzeichnis wechseln
:::

:::
::::
