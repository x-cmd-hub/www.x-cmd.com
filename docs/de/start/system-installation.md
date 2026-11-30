---
url: /de/start/system-installation.md
---

# x-cmd über den Systempaketmanager installieren

x-cmd lässt sich über den integrierten Paketmanager deines Systems installieren.

:::warning
Die Installation von `x-cmd` über den Systempaketmanager ist noch experimentell. Bitte vorsichtig verwenden.
:::

## Merkmale der Installation über den Systempaketmanager

1. x-cmd ist darauf ausgelegt, ohne besondere Rechte zu arbeiten, deshalb wird es standardmäßig nur im Benutzerbereich des aktuellen Benutzers installiert. Die aktuelle Version hat die gemeinsame Nutzung von Daten durch mehrere Benutzer noch nicht umgesetzt. Für `x-cmd`-Instanzen, die über den Systempaketmanager installiert wurden, muss jeder Benutzer sie separat aktivieren und einrichten.

2. Obwohl `x-cmd` als externes Kommando aufgerufen werden kann, liegt sein Vorteil in der tiefen Anpassung und der Integration in die interaktive Shell. `x-cmd` beim Start der Shell zu laden holt die Vorteile der Module heraus (schnellerer Start, automatische Anpassung von Umgebungsvariablen usw.).

## Installationsablauf und Prinzipien

Die Installation von `x-cmd` über den Paketmanager legt im Grunde eine stabile Version des `x-cmd`-Quellcodes in einem global lesbaren Verzeichnis (z. B. `/usr/share/x-cmd`) ab und setzt ein ausführbares Skript namens `x-cmd` in `/usr/bin`.

Da sich die Installation über den Systempaketmanager nicht eignet, um das HOME-Verzeichnis eines bestimmten Benutzers zu verändern, musst du nach der erfolgreichen Installation den Befehl `x-cmd` explizit aufrufen, um die Aktivierung abzuschließen. Dieser Schritt kopiert den Quellcode aus `/usr/share/x-cmd` in das Verzeichnis `$HOME/.x-cmd.root` deines Benutzers.

:::tip Warum kopieren statt Symlinks verwenden?
So vermeidest du Probleme mit fehlendem Code oder inkonsistenten Versionen in der Benutzerumgebung, wenn der Systempaketmanager `x-cmd` später aktualisiert oder entfernt. Diese Methode stellt die Unabhängigkeit und Stabilität jeder Benutzerumgebung sicher.
:::

<!-- :::info Über Versionen
Aufgrund der Prüfzyklen bei der Einreichung kann die x-cmd-Version in den Systempaketmanagern eine ältere stabile Version sein (in der Regel 5-10 Nebenversionen zurück). Nach der Aktivierung kannst du mit `x upgrade` auf die neueste Version aktualisieren.
::: -->

:::

## Aktuell unterstützte Systempaketmanager

::::ol
:::li Schritt 1: Paketmanager passend zum System auswählen

| Systempaketmanager | Installationsbefehl |
|-------------|---------|
| homebrew | `brew install x-cmd` |
| aur | `yay -S x-cmd` oder `paru -S x-cmd` |
| apt ⏳ | `sudo apt install x-cmd` |
| apk ⏳ | `sudo apk add x-cmd` |
| dnf ⏳ | `sudo dnf install x-cmd` |
| pacman ⏳ | `sudo pacman -Sy x-cmd` |

⏳ = Wartet auf Community-Review
:::

:::li Schritt 2: Nach der erfolgreichen Installation in der aktuellen Benutzerumgebung aktivieren
```bash
x-cmd
```

Der Aktivierungsbefehl installiert `x-cmd` in das Benutzerverzeichnis (`$HOME/.x-cmd.root`) und richtet die Shell-Umgebung ein.

**Bitte führe diesen Schritt unbedingt aus!**
:::

:::li Schritt 3: (Optional) Nicht-POSIX-Shell einrichten

Schritt 2 richtet das Laden für Nicht-POSIX-Shells nicht automatisch ein. Du musst es explizit setzen:

| Nicht-POSIX-Shell | Konfigurationsbefehl |
|---------------|---------|
| fish | `x-cmd fish --setup` |
| elvish | `x-cmd elv --setup` |
| nushell | `x-cmd nu --setup` |
| xonsh | `x-cmd onsh --setup` |
| csh | `x-cmd csh --setup` |

Wenn die Shell x-cmd bereits geladen hat, kannst du direkt `x` statt `x-cmd` verwenden.
:::
::::

## Zukünftige Entwicklungsrichtungen

::::ul
:::li Gemeinsamer x-cmd-Quellcode für mehrere Benutzer
Die aktuelle Installations- und Aktivierungsstrategie auf Systemebene ist sehr konservativ, Stabilität und Verfügbarkeit stehen an erster Stelle. Der x-cmd-Quellcode ist klein (nur 1.5MB gzip-komprimiert), daher besteht wenig Bedarf für eine Optimierung des Speicherplatzes.
:::
:::li Geteiltes [x-cmd Paket](/de/pkg.md), um doppelte Downloads zu vermeiden (hohe Priorität)
1. **Erste Optimierung -- Netzwerk**: Zuerst soll der Download-Cache zwischen den Benutzern geteilt werden, damit Installationspakete nicht mehrfach heruntergeladen werden. Verwende eine strenge Hash-Prüfung, damit der Benutzer-Cache nicht manipuliert oder gefälscht werden kann.
2. **Zweite Optimierung -- Speicherplatz**: Überlege, Symlinks oder Hardlinks zu verwenden, um Softwareinstallationen zwischen mehreren Benutzern zu teilen. Das erfordert, dass Benutzer den privilegierten Modus verwenden oder bestimmte Benutzer/Gruppen zur Verwaltung des gemeinsamen Speicherbereichs einsetzen.
:::
::::

## FAQ

:::details Warum die Installation über den Systempaketmanager unterstützen, wenn es bereits ein Installationsskript gibt? {open}

Systempaketmanager passen besser zu den Gewohnheiten der Benutzer einer Distribution, fügen sich natürlich in den Softwareverwaltungs-Workflow des Systems ein und vereinheitlichen Installation, Upgrade, Deinstallation und Versionsverwaltung. Sie eignen sich außerdem besser für Docker, CI/CD und Unternehmensumgebungen. Darüber hinaus bieten Systempaketmanager eine Installation auf Systemebene: einmal für alle Benutzer des Systems installieren. Die Unterstützung von Systempaketmanagern soll deshalb nicht das Installationsskript ersetzen, sondern x-cmd dabei helfen, sich besser in das Ökosystem jeder Distribution einzufügen.

:::

:::details Der Befehl `x` funktioniert nach der Installation nicht? {open}
Stelle bitte sicher, dass du den Befehl `x-cmd` ausgeführt hast, um x-cmd in der aktuellen Benutzerumgebung zu aktivieren.

Falls es immer noch nicht funktioniert, prüfe bitte, ob deine Shell-Konfigurationsdatei (z. B. `.bashrc`, `.zshrc` usw.) korrekt mit den x-cmd-Umgebungsvariablen und Shell-Funktionen konfiguriert ist. Du kannst versuchen, die Shell neu zu starten oder die Konfigurationsdatei deiner Shell manuell zu sourcen.
:::

<!-- :::details Die über den Systempaketmanager installierte `x-cmd`-Version ist zu alt? {open}
Die `x-cmd`-Version in den Systempaketmanagern hinkt meist etwas hinter der neuesten stabilen Version hinterher. Nach der Aktivierung von `x-cmd` kannst du mit dem Befehl `x upgrade` auf die neueste Version aktualisieren.

Beachte, dass dies nur die `x-cmd`-Version im aktuellen Benutzerverzeichnis aktualisiert; die Version im globalen Systemverzeichnis bleibt die alte Version.
::: -->

:::details Wie deinstalliere ich `x-cmd`, das über den Systempaketmanager installiert wurde? {open}
Verwende zum Deinstallieren den Befehl des entsprechenden Paketmanagers. Systeme mit `apt` können `x-cmd` zum Beispiel mit dem Befehl `sudo apt remove x-cmd` deinstallieren.

Nach der Deinstallation musst du das Verzeichnis `$HOME/.x-cmd.root` eventuell manuell löschen und die Konfigurationen rund um `x-cmd` in den Shell-Konfigurationsdateien aufräumen.
:::

:::details Warum muss der `x-cmd`-Quellcode in das Benutzerverzeichnis kopiert werden? {open}
Wie oben bereits erwähnt, geht es darum, die `x-cmd`-Umgebung des Benutzers nicht zu beeinträchtigen, wenn der Systempaketmanager `x-cmd` aktualisiert oder entfernt. Das Kopieren des Quellcodes stellt die Unabhängigkeit und Stabilität der `x-cmd`-Umgebung jedes Benutzers sicher.
:::

:::details Was ist der Unterschied zwischen der Installation über den Systempaketmanager und der manuellen Installation? {open}
Die Hauptunterschiede liegen im Installationsort und in der Versionsverwaltung:
- Die Installation über den Systempaketmanager installiert `x-cmd` in das globale Systemverzeichnis und verwaltet die Versionen über den Systempaketmanager
- Die manuelle Installation installiert `x-cmd` in das Benutzerverzeichnis und die Versionen verwaltet der Benutzer
- Die Installation über den Systempaketmanager erfordert eine manuelle Aktivierung durch den Benutzer, während die manuelle Installation die Aktivierung meist automatisch abschließt
:::

:::
