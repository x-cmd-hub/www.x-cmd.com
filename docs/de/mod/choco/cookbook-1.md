---
url: /de/mod/choco/cookbook-1.md
---

# x choco - Windows-Paketverwaltung mit Chocolatey vereinfachen

## Einführung

Das Modul `x choco` ist ein Kommandozeilenwerkzeug für Entwickler und Administratoren von Windows-Systemen. Es nutzt den leistungsfähigen Paketmanager Chocolatey, um Installation, Aktualisierung und Deinstallation von Windows-Software zu vereinfachen. `x choco` läuft in Umgebungen wie WSL2 oder Git Bash, ohne dass du zu PowerShell wechseln musst, und steigert dadurch deine Arbeitseffizienz.


## Hauptfunktionen

`x choco` bietet die folgenden Kernfunktionen:

::::ul

::: li **Paketinstallation**
Mit `install` installierst du Pakete aus Chocolatey-Feeds oder lokale `nuspec`- / `nupkg`-Dateien.

```bash
# Paket aus der Chocolatey-Quelle installieren
x choco install <package_name>

# Aus lokaler nuspec-Datei installieren
x choco install <path/to/nuspec>

# Aus lokaler nupkg-Datei installieren
x choco install <path/to/nupkg>
```
:::

::: li **Deinstallation**
Mit `uninstall` entfernst du ein oder mehrere Pakete (oder `all` – vorsicht verwenden).

```bash
# Einzelnes Paket deinstallieren
x choco uninstall <package_name>

# Mehrere Pakete deinstallieren
x choco uninstall <package_name1> <package_name2> ...

# Alle Pakete deinstallieren (nur mit Vorsicht verwenden!)
x choco uninstall all
```
:::

::: li **Proxy-Einstellungen**
`x choco proxy` konfiguriert HTTP/HTTPS-Proxys für eingeschränkte Netzwerke.

```bash
# Proxy konfigurieren (Beispiel)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **Ausführung mit erhöhten Rechten**
Verwende `x choco admin`, wenn eine Chocolatey-Operation als Administrator laufen muss.

```bash
# Paket mit Administratorrechten installieren
x choco admin install <package_name>
```
:::

::: li **Weiterleitung an das native `choco`**
`x choco -- <choco_command>` reicht an die offizielle Chocolatey-CLI weiter und deckt damit alle Funktionen ab.

```bash
# Nativen choco search-Befehl ausführen
x choco -- search <keyword>
```
:::

::::


## Erweiterte Nutzung

### Konfigurationsdateien

(Dieser Abschnitt kann um Erläuterungen zu Konfigurationsdateien ergänzt werden, etwa wie du Standardquellen einrichtest und wie du mehrere Konfigurationsdateien für verschiedene Umgebungen verwaltest.)


### Vervollständigungshinweise

`x choco` bietet eine Befehlsvervollständigung, damit du Befehle und Parameter schnell eingibst. (Dieser Abschnitt kann um Anweisungen ergänzt werden, wie du die Vervollständigungshinweise aktivierst.)


## Beispiele

Hier sind einige Anwendungsbeispiele für `x choco`:

::::ul

::: li Git installieren

```bash
x choco install git
```
:::

::: li Node.js deinstallieren

```bash
x choco uninstall nodejs
```
:::

::: li Nach Paketen mit "python" suchen

```bash
x choco -- search python
```
:::

::: li Chocolatey mit Administratorrechten aktualisieren

```bash
x choco admin upgrade chocolatey
```
:::

::::


## Zusammenfassung

Das Modul `x choco` verbessert die Effizienz der Paketverwaltung unter Windows erheblich, indem es die Nutzung von Chocolatey vereinfacht. Es ist leicht zu bedienen, leistungsfähig und ideal für Windows-Entwickler und Systemadministratoren. Besuche [https://x-cmd.com](https://x-cmd.com) für weitere Informationen.
