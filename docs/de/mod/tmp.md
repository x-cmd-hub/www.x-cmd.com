---
url: /de/mod/tmp.md
---
# x tmp

Plattformübergreifendes Werkzeug zur Verwaltung temporärer Dateien und Verzeichnisse.

Unterstützt das Abrufen temporärer Pfade, das Erstellen temporärer Dateien/Verzeichnisse und das Setzen eines temporären Stammverzeichnisses.

Erkennt automatisch das temporäre Systemverzeichnis ($TMPDIR) und sorgt so für plattformübergreifende Kompatibilität.


::: tip Verwendet standardmäßig die Umgebungsvariable $TMPDIR des Systems als temporäres Verzeichnis.
Mit `x tmp root set <path>` kann ein benutzerdefiniertes temporäres Stammverzeichnis gesetzt werden.

Mit `x tmp root` oder `x tmp root get` lässt sich die aktuelle Einstellung anzeigen.



**Für Entwickler**: Subcommands mit dem Suffix `_` (path_, mkdir_, mkfile_, root_) sind interne

Hochleistungsvarianten, die Ergebnisse in der Variablen `x_` statt auf stdout speichern,

sodass sie in Skripten wiederverwendet werden können. Sie bieten keine Hilfe- oder Vervollständigungsunterstützung,

um den Overhead zu minimieren.
:::


## Beispiele

Beispiel: Pfad des temporären Systemverzeichnisses abrufen

```sh
x tmp path
```

Beispiel: vollständigen temporären Pfad für einen Unterpfad abrufen

```sh
x tmp path myapp/logs
```

Beispiel: aktuelles temporäres Stammverzeichnis anzeigen (Standard: get)

```sh
x tmp root
```

Beispiel: aktuelles temporäres Stammverzeichnis abrufen

```sh
x tmp root get
```

Beispiel: benutzerdefiniertes temporäres Stammverzeichnis setzen

```sh
x tmp root set /var/tmp
```

Beispiel: Unterverzeichnis im temporären Verzeichnis erstellen

```sh
x tmp mkdir mydir
```

Beispiel: temporäres Verzeichnis mit zufälligem Suffix erstellen

```sh
x tmp mkdir --prefix myapp
```

Beispiel: leere Datei im temporären Verzeichnis erstellen

```sh
x tmp mkfile myfile.txt
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tmp path](/de/mod/tmp/path.md) | Pfad des temporären Verzeichnisses abrufen, optional mit Unterpfad |
| [x tmp mkfile](/de/mod/tmp/mkfile.md) | Leere Datei im temporären Verzeichnis erstellen |
| [x tmp mkdir](/de/mod/tmp/mkdir.md) | Temporäres Unterverzeichnis erstellen, --prefix für zufälligen Suffix verwenden |
| [x tmp root](/de/mod/tmp/root.md) | Verwaltung des temporären Stammverzeichnisses (Standard: get) |
