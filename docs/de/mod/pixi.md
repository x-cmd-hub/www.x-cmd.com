---
url: /de/mod/pixi.md
---
# x pixi

Pixi ist ein plattformübergreifender, mehrsprachiger Paketmanager und Workflow-Tool auf Basis des conda-Ökosystems. Die offizielle Website ist https://prefix.dev/

Dieses Modul verwendet zunächst jede in der aktuellen Umgebung verfügbare PixiJS-Installation. Wird keine gefunden, führt es automatisch `x pixi --install` aus, um Pixi zu installieren und zu aktivieren.

Dieses Modul soll vor allem die Benutzererfahrung beim Installieren und Verwenden von Pixi verbessern, etwa durch den Codeberg-Pixi-Spiegelserver, der die Download-Geschwindigkeit für Benutzer in China erhöht.

Außerdem stellt es den Befehl `la` zur interaktiven Suche und Vorschau installierbarer Pixi-Pakete bereit und bietet x-cmd-artige Befehle wie `use` und `unuse` zur Verwaltung globaler Pakete in der aktuellen Benutzerumgebung.

## Beispiele

Installation der fish-Shell und jq in der Benutzerumgebung. Entspricht `pixi global install fish jq`

```sh
x pixi use fish jq
```

Die Pakete und Abhängigkeiten in der Benutzerumgebung auflisten.

```sh
x pixi use ls
```

Die interaktive App verwenden, um alle verfügbaren Pakete zu durchsuchen

```sh
x pixi
```

Den Befehl yq global mit pixi installieren

```sh
x pixi g install yq
```

Pixi in der aktuellen Benutzerumgebung aktivieren.

```sh
x pixi --activate
```

Pixi in der aktuellen Benutzerumgebung aktivieren.

```sh
x pixi --deactivate
```

Pixi installieren (standardmäßig die neueste Version)

```sh
x pixi --upgrade
```

Pixi installieren (standardmäßig die neueste Version)

```sh
x pixi --install
```
## Einführung



Das `x pixi`-Modul ist ein vom x-cmd-Team mit posix shell entwickeltes Werkzeug, das die pixi-Befehle erweitert. Es verbessert die Installation und die Nutzung von pixi auf folgende Weise:
1. Es bietet eine Autovervollständigung für advise. Für Nutzer in China gibt es zusätzlich eine lokalisierte Version von advise.
2. Für Nutzer in China, die beim Zugriff auf Github mit Netzwerkproblemen zu kämpfen haben, nutzen wir einen Spiegel auf Codeberg, um den Download und die Installation von pixi zu beschleunigen.
3. Es bietet eine Dokumentationssuche. Du kannst die Dokumentation auf der Website pixi.sh direkt aus der Kommandozeile durchsuchen und so schnell die gewünschte pixi-Dokumentation finden.
4. Es stellt den Befehl `la` bereit. In einer interaktiven Umgebung nutzt er `fzf` als interaktives Framework und hilft dir, die benötigte Software schnell zu finden und Informationen zu ihr anzuzeigen.



## prefix-dev/pixi



[`pixi`](https://github.com/prefix-dev/pixi) ist ein Paket- und Workflow-Verwaltungswerkzeug, das vom [prefix-dev-Team](https://github.com/prefix-dev) in Rust entwickelt wurde. Es kann verschiedene Software-Werkzeuge herunterladen und installieren (Python, Git, Vim, jq usw.) und Projektumgebungen, Abhängigkeiten, Aufgaben und mehr verwalten.



Aufbauend auf dem Conda-Ökosystem ist `pixi` sowohl mit Conda als auch mit dem PyPI-Ökosystem kompatibel. Anders als Conda wird `pixi` zu einer einzigen ausführbaren Datei kompiliert, was eine schnellere Auflösung von Abhängigkeiten und Paketinstallation, einen geringeren Speicherbedarf und umfassendere Projektmanagement-Funktionen bedeutet. Eine ausgezeichnete Wahl für Conda-Nutzer, die eine schlanke und effiziente Lösung suchen.

## Verwendung

```sh
x pixi [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert `pixi` Unterbefehl oder Optionen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pixi unuse](/de/mod/pixi/unuse.md) | Deinstallation des Softwarepakets in der Benutzerumgebung. Entspricht `x pixi use rm` oder `pixi global uninstall`. |
| [x pixi use](/de/mod/pixi/use.md) | Verwaltung von Softwarepaketen in der Benutzerumgebung. Standardmäßig entspricht dies dem Ausführen von `x pixi use add <pkg> [pkg...]` oder `pixi global install <pkg> [pkg...]`. |
| [x pixi --install](/de/mod/pixi/--install.md) | Installation der angegebenen pixi-Version |
| [x pixi --uninstall](/de/mod/pixi/--uninstall.md) | Pixi deinstallieren und zugehörige Daten entfernen (das .pixi-Verzeichnis im HOME-Verzeichnis). |
| [x pixi --activate](/de/mod/pixi/--activate.md) | Pixi aktivieren, sodass global installierte Software direkt ausgeführt werden kann |
| [x pixi --deactivate](/de/mod/pixi/--deactivate.md) | Wenn pixi deaktiviert ist, lädt die neu gestartete Shell die Umgebungsvariablen von pixi wie PATH nicht automatisch. Das bedeutet, dass global über pixi installierte Software nicht mehr verfügbar ist. |
| [x pixi --upgrade](/de/mod/pixi/--upgrade.md) | Pixi auf die neueste Version aktualisieren. |
| [x pixi la](/de/mod/pixi/la.md) | Die von pixi unterstützten Pakete auflisten |
| [x pixi ddgo](/de/mod/pixi/ddgo.md) | Die Website pixi.sh nach dem angegebenen Inhalt durchsuchen |
| [x pixi --](/de/mod/pixi/--.md) | Den Befehl pixi direkt ausführen |
