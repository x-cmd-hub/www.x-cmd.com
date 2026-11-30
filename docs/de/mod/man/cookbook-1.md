---
url: /de/mod/man/cookbook-1.md
---

# x man - Der verbesserte man-Befehl

Der Befehl `x man` ist eine Erweiterung des Standardbefehls `man` und macht das Abfragen und Nutzen von Manpages komfortabler: mit unscharfer Suche über `fzf`, Befehlserklärungen aus `mankier` und direktem Zugriff auf tldr-Seiten.

## Schnellstart

```sh
x man ls          # ls-Manual ansehen
x man git         # git-Manual ansehen
```

## Grundlegende Verwendung

Die grundlegende Verwendung des Befehls `x man` sieht so aus:

```bash
x man [OPTION] [keyword]
```

Oder du nutzt die kürzere Syntax:

```bash
x man :[keyword]
```

`keyword` steht für den Befehl oder das Stichwort, das du nachschlagen möchtest.

## Hauptfunktionen

### 1. Unscharfe Suche mit fzf

`x man` nutzt standardmäßig `fzf` und zeigt damit eine interaktive Liste der Manpages an, in der du zielschnell die gesuchte Dokumentation findest. Probiere es direkt aus, indem du `x man` ohne Parameter aufrufst:

```bash
x man
```

<!-- ![x man fzf](/de/image/mod/xman_fzf.png)  *(Mit echtem Screenshot ersetzen)* -->
*(Bitte ersetze `/image/mod/xman_fzf.png` durch den tatsächlichen Pfad der Screenshot-Datei)*

### 2. Direkter Zugriff auf tldr-Seiten

Mit dem Präfix `:` findest du schnell tldr-Seiten:

```bash
x man :ssh
```

Damit wird direkt die tldr-Seite für den Befehl `ssh` angezeigt – mit knappen und klaren Hinweisen zur Nutzung.

### 3. Befehle mit mankier erklären lassen

Mit der Option `--explain` oder `-e` bekommst du ausführlichere Befehlserklärungen von `mankier`:

```bash
x man -e ssh
```

Damit erklärt `mankier` den Befehl `ssh` – mit deutlich verständlicheren Beschreibungen.

### 4. Manpages nach Stichwort durchsuchen

Mit der Option `-k` durchsuchst du Manpages nach Stichworten:

```bash
x man -k disk
```

Damit werden in einer interaktiven Oberfläche alle Manpages aufgelistet, die das Stichwort "disk" enthalten.

## Erweiterte Verwendung

### Eigene Konfiguration (geplante Funktion, nur als Ausblick)

Künftige Versionen könnten eigene Konfigurationen unterstützen, etwa ein bestimmtes `fzf`-Theme oder andere Personalisierungsoptionen.

## Zusammenfassung

Der Befehl `x man` steigert die Effizienz beim Finden und Nutzen von Manpages erheblich, indem er Werkzeuge wie `fzf` und `mankier` einbindet. Ob du schnell die Dokumentation zu einem Befehl nachschlagen oder die Nutzung tiefgehend verstehen willst: `x man` bietet dir bequeme Lösungen.
Weitere Informationen findest du unter [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man).
