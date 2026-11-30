---
url: /de/mod/cosmo/cookbook-1.md
---

# C-Sprache „Einmal kompilieren, überall ausführen“? Die ultimative Lösung für C-Entwickler, die du nicht verpassen solltest | Cosmopolitan

In der modernen Softwareentwicklung ist **plattformübergreifendes Bauen und Verteilen** schon immer ein schwieriges Problem gewesen, das sich nur schwer vollständig lösen lässt. Viele Sprachen und Frameworks bieten zwar plattformübergreifende Fähigkeiten, die meisten verlangen aber entweder Performance-Verzicht oder große Laufzeitumgebungen. C/C++ sind als leistungsfähige Systemsprachen bei der Kontrolle auf tiefer Ebene und der Ausführungseffizienz unersetzlich, verlangen beim plattformübergreifenden Bauen und Verteilen aber mühsame Kompilier- und Paketierungsprozesse für mehrere Plattformen.

Die **Cosmopolitan C Library** (abgekürzt Cosmopolitan oder Cosmo) entstand in diesem Kontext. Entwickelt von Justine Tunney, ist ihr Ziel, C-Programme in ein spezielles Binärformat zu übersetzen – APE (Actually Portable Executable). Dateien in diesem Format laufen nativ unter **Windows, Linux, macOS, FreeBSD, OpenBSD, NetBSD und sogar im BIOS** und erfüllen damit wirklich „einmal kompilieren, überall ausführen“.

## Der Kernwert von Cosmopolitan

Cosmopolitan löst vor allem die folgenden Probleme:

::::ul
:::li **Einheitliche Verteilung**: Entwickler müssen nur eine einzige Binärdatei bauen, die direkt auf mehreren Betriebssystemen läuft, was die Kosten für die Pflege plattformspezifischer Build-Systeme senkt.
:::li **Keine Abhängigkeiten**: Es ist keine virtuelle Maschine und kein Interpreter nötig – die erzeugten nativen Binärdateien sind schlanker und effizienter.
:::li **Performance-Garantie**: Im Vergleich zu anderen libc-Implementierungen setzt Cosmopolitan auf Vektorisierungsoptimierungen in Basisbibliotheken wie der String-Verarbeitung, und gängige CLI-Werkzeuge können dadurch sogar noch höhere Performance erzielen.
:::

:::
:::
::::

## Cosmopolitan-Anwendungen ausführen

Um die Hürde für die Nutzung von Cosmopolitan zu senken, bietet **x-cmd** das Modul `x cosmo`, das einheitliche Funktionen zum Ausführen, Installieren und Verwalten von mit Cosmopolitan kompilierten Anwendungen bereitstellt. Verglichen mit dem manuellen Herunterladen und direkten Aufrufen von APE-Dateien liegt `x cosmo` näher an den Gewohnheiten des täglichen Gebrauchs und erlaubt es Nutzern, schnell mit Cosmo-Anwendungen zu arbeiten und sie zu verwalten.

### 1. Einfache Ausführung

Die einfachste Verwendung von `x cosmo` ist, eine mit Cosmopolitan kompilierte Anwendung direkt zu starten. Zum Beispiel Lua auszuführen:

```bash
x cosmo lua [args]
```

Ist es das erste Mal, lädt das Werkzeug automatisch den APE-Loader herunter und legt ihn lokal zwischengespeichert ab, danach läuft es direkt. Du musst dich weder um das zugrunde liegende Binärformat noch um Kompatibilitätsprobleme kümmern.

Du kannst das Programm auch im interaktiven Modus auswählen:

```bash
x cosmo
```

Sobald du in der TUI-Oberfläche bist, kannst du die auszuführende Cosmo-Anwendung per Tastatur auswählen.


### 2. Installation und Bereitstellung

Anders als beim reinen Ausführen unterstützt `x cosmo` auch die Installation von Programmen in bestimmte Verzeichnisse oder in den PATH, damit du sie dauerhaft nutzen kannst.

::::ul
:::li Lua in ein bestimmtes Verzeichnis installieren:

```bash
x cosmo -i lua ~/tools
```

So findest du die Lua-Ausführungsdatei unter `~/tools`.

:::li Ein Installationsverzeichnis im PATH auswählen und `make` ablegen:

```bash
x cosmo -i make
```

Das Werkzeug listet alle Verzeichnisse im PATH interaktiv auf. Nach der Auswahl eines Verzeichnisses installiert das Programm automatisch `make`, sofort einsatzbereit.
:::

Dieser Ansatz eignet sich besonders für Teamumgebungen, in denen Entwickler eine Reihe gängiger Werkzeuge schnell auf ihren Entwicklungsrechnern oder in Container-Umgebungen bereitstellen können.


:::
::::

### 3. Verwaltung der globalen Umgebung

`x cosmo` bietet Funktionen ähnlich eines Paketmanagers: Anwendungen lassen sich zur globalen Umgebung hinzufügen oder daraus entfernen.

::::ul
:::li Werkzeug zur globalen Umgebung hinzufügen:

```bash
x cosmo --use lua
```

:::li Aus der globalen Umgebung entfernen:

```bash
x cosmo --unuse lua
```
:::

So kannst du eine Anwendung systemweit bequem aktivieren oder deaktivieren, ohne den PATH manuell anzupassen.


:::
::::

### 4. Programmort und Informationsabfrage

::::ul
:::li Installationspfad einer Anwendung abfragen:

```bash
x cosmo --which lua
```

:::li Alle verfügbaren Anwendungen interaktiv ansehen:

```bash
x cosmo --ls
```

:::li Alle unterstützten Cosmo-Anwendungen auflisten:

```bash
x cosmo --ll
```

:::li Autoreninfo zu Cosmopolitan anzeigen:

```bash
x cosmo --author
```
:::

Diese Funktionen machen `x cosmo` sowohl zu einem Werkzeugausführer als auch zu einem „Cosmo-Anwendungsindex“, der dir hilft, Anwendungen schnell zu finden und zu verstehen.


:::
:::
:::
::::

### 5. Beispiele für Einsatzszenarien

::::ul
:::li **Schnell plattformübergreifende Anwendungen ausprobieren**: Neue Nutzer können einfach `x cosmo <bin>` ausführen, um ein plattformübergreifendes Programm ohne Abhängigkeiten zu testen.
:::li **Team-Entwicklungsumgebung**: Teams können mit `x cosmo -i` Werkzeuge (wie `make`, `vim`, `lua`) gesammelt installieren und so Inkonsistenzen der Umgebung durch unterschiedliche Betriebssysteme vermeiden.
:::li **Temporäre Werkzeugnutzung**: Für gelegentlich benötigte Programme kannst du sie mit `x cosmo --use` global aktivieren und mit `x cosmo --unuse` wieder deaktivieren, so bleibt die Umgebung sauber.
:::li **Container- und CI/CD-Umgebungen**: Beim Bauen von Container-Images oder CI/CD-Pipelines installierst du Binärdateien direkt über `x cosmo`, was Abhängigkeitsebenen reduziert und das Image schlanker hält.
:::


:::
:::
:::
::::

## Typische Anwendungsszenarien

1. **Plattformübergreifende Verteilung**
   Von Entwicklern kompilierte Cosmo-Anwendungen können direkt an Nutzer ausgeliefert werden. In Verbindung mit der Verwaltung über `x cosmo` entfällt die Unterscheidung der Betriebssysteme, was die Release- und Wartungskosten stark senkt.

2. **Forschung und Lehre**
   Lehrende können über `x cosmo` experimentelle Werkzeuge schnell verteilen und so sicherstellen, dass Studierende auf unterschiedlichen Systemen einheitliche Ergebnisse erhalten.

3. **Betrieb und Notfallmanagement**
   Betriebsmitarbeiter können notwendige Werkzeuge (wie `curl`, `vim`) über `x cosmo` schnell auf verschiedenen Plattformen installieren, ohne sich mit komplexen Abhängigkeitsproblemen herumschlagen zu müssen – ideal für Notfallsituationen.
