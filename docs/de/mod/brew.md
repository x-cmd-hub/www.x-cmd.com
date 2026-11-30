---
url: /de/mod/brew.md
---
# x brew

Erweiterter Homebrew-Befehls-Wrapper für die Paketverwaltung unter macOS und Linux.

Bietet bequeme Unterbefehle zum Installieren und Auflisten von Paketen

sowie zum Verwalten von Mirrors, Proxys und Analysen.

## Beispiele

Beispiel: Mit einer TUI-Anwendung die zu installierende Software auswählen

```sh
x brew
```

Beispiel: Mehrere Pakete mit brew installieren

```sh
x brew install curl wget git
```

Beispiel: Alle installierten Pakete auflisten

```sh
x brew ls
```

Beispiel: Alle installierbaren Homebrew-Casks auflisten

```sh
x brew lr --casks
```

Beispiel: Die Tsinghua-Quelle für Homebrew einrichten

```sh
x brew mirror set tuna
```

Beispiel: brew-Analysen deaktivieren, um Datenschutzrisiken zu verringern

```sh
x brew analytics off
```
## Einführung



Das brew-Modul ist darauf ausgerichtet, das Homebrew-Erlebnis auf der Kommandozeile zu verbessern. Es bietet zusätzliche nützliche Funktionen wie das Ändern der Homebrew-Downloadquellen, das Einrichten von Proxies und das Ansehen von Download-Daten.



## Privatsphäre schützen, indem Homebrew-Analysen deaktiviert werden



Homebrew [sammelt standardmäßig Nutzungsdaten](https://docs.brew.sh/Analytics) (etwa Installations-, Deinstallations- und Update-Daten von Software), um die Installation und Nutzung der Software besser zu optimieren. Wir empfehlen, diese Funktion zu deaktivieren, um deine Privatsphäre zu schützen.


```bash
x brew a off
```



## Erweiterte Funktionen


1. `x brew mirror` : Verwaltet die Homebrew-Spiegelquellen und hilft dir beim Wechsel zwischen verschiedenen Spiegeln wie Alibaba, Tsinghua und USTC.
2. `x brew proxy` : Anders als mirror richtet proxy einen Proxy für Homebrew ein. Du kannst einen globalen Proxy setzen oder einen, der nur für die aktuelle Shell-Sitzung gilt.
3. `x brew analytics data` :
   - Ruft Software-Downloaddaten aus den offiziellen Homebrew-Statistiken über die Website [Homebrew Formulae](https://formulae.brew.sh/analytics/) ab.
   - Die Daten lassen sich mit den Parametern `--json|--csv` im JSON- oder CSV-Format ausgeben.
   - Standardmäßig öffnet es die x-cmd-eigene CSV-App im TUI-Format und zeigt die Daten als Tabelle, sortiert nach Downloadvolumen in absteigender Reihenfolge.
4. `x brew` | `x brew analytics` : Du kannst stattdessen einfach `x brew` oder `x brew analytics` verwenden, um über eine interaktive Oberfläche die zu installierenden Anwendungen auszuwählen und die Downloaddaten anzusehen.

## Verwendung

```sh
x brew
```