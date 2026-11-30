---
url: /de/mod/docker/cookbook-1.md
---

# x docker Anleitung: Terminal-Interaktion + GUI, Container-Management mit hoher Effizienz

In modernen Entwicklungs- und Betriebsabläufen ist Docker eine der zentralen Infrastrukturkomponenten. Um die tägliche Bedienung effizienter und lesbarer zu machen, kapselt der Befehl `x docker` die nativen Docker-Befehle und sorgt so für ein einheitlicheres, interaktiveres und an verschiedene Szenarien anpassbares Erlebnis.

Dieser Leitfaden behandelt vier Kernbefehle von `x docker`:

* `x docker ps`: Aktuell laufende Container auflisten
* `x docker images`: Heruntergeladene Images ansehen
* `x docker fz`: Container oder Images über eine interaktive Oberfläche filtern und bedienen
* `x docker lz`: Container-Status und Log-Ausgabe in strukturierter Ansicht überwachen

Zusammen mit den passenden Szenarien, den Interaktionsfunktionen und der Gestaltungsphilosophie hilft das dir, bei der täglichen Verwaltung von Docker-Containern Effizienz zu gewinnen und Kosten zu senken – egal ob du Entwickler, Tester oder Betriebspersonal bist, davon profitierst du.

Um wiederholte Eingaben zu reduzieren und die Bedienung effizienter zu machen, bietet `x docker` den Standard-Alias `xd` sowie Unterstützung für Befehlsvervollständigung. Drücke im interaktiven Terminal auf Tab, um Unterbefehle und Parameter schnell zu vervollständigen und dir das Merken zu ersparen. In den folgenden Beispielen verwenden wir der Einfachheit halber den Kurzalias `xd`, damit du die Rolle und das Zusammenspiel der Befehle leichter verstehst.

## 1. Informationsabfragen: `xd ps` und `xd images`

Diese beiden Befehle sind die am häufigsten genutzten Grundoperationen für Docker-Nutzer. In `x docker` behalten sie nicht nur ihre ursprüngliche Bedeutung, sondern schalten auch automatisch die Darstellungsart an die Terminalumgebung an: Unterstützt das Terminal eine interaktive Oberfläche (etwa TTY), zeigt es Container- oder Image-Informationen in TUI-Form an; in Skripten oder einer reinen Textumgebung fällt es automatisch auf strukturierte CLI-Ausgabe zurück, die mit automatisierten Aufgaben kompatibel ist.

### `xd ps`

![1](/de/image/mod/docker.1_1.webp)

Funktion: Listet die Container auf, die aktuell im System laufen.

Funktionen (interaktiver Modus):

* Unterstützt Scrollen nach oben und unten, um die Containerliste zu durchsuchen;
* Zeigt wichtige Informationen wie Containername, Image, Status und Ports;
* Schnelle Fuzzy-Suche, um in die Detailansicht eines Containers zu wechseln;
* Öffnet ein Betriebsmenü, um exec, stop, inspect und weitere Aktionen auszuführen.

### `xd images`

![2](/de/image/mod/docker.1_2.webp)

Funktion: Listet alle lokalen Docker-Images auf dem aktuellen Host auf.

Funktionen (interaktiver Modus):

* Image-ID, Repository, Tag und Größe auf einen Blick;
* Unterstützt schnelle Suche sowie den Vergleich von Image-Größen und -Versionen;
* Ermöglicht den Wechsel in die Image-Detailansicht oder in das Betriebsmenü, um delete, run und weitere Aktionen auszuführen.

### Anwendungsbeispiele

* Wenn du schnell den Status eines Service-Containers finden willst;
* Vor der Stapelbereinigung ungenutzter Images, zur Kontrolle vor dem Löschen;
* Für ein einheitliches Ausgabeverhalten in CI/CD, beim Remote-Debugging und in anderen Umgebungen ohne UI.

Dieser automatische Anpassungsmechanismus spiegelt eines der Kernkonzepte von `x docker` wider: **automatisch zwischen interaktivem und reinem Textmodus umschalten und damit Bedienung durch Menschen und Skript-Automatisierung ausbalancieren.**

## 2. Zentraler interaktiver Befehl: `xd fz`

`xd fz` ist der interaktivste und effizienteste Befehl im `x docker`-Werkzeugkasten. Auf Basis einer mit `fzf` umgesetzten TUI-Oberfläche vereint er die Verwaltungsfunktionen für Images und Container und bietet einheitliches Browsen, Fuzzy-Suche, Vorschau und Bedienung. Für die tägliche, häufige Nutzung ist er das wichtigste Werkzeug.

### Funktionsübersicht

* 📦 Wechsel zwischen Image- und Container-Ansicht (Tastenkürzel: `tab` oder `ctrl-s`);
* 🔍 Live-Vorschau der `docker inspect`-Ausgabe des gewählten Eintrags (mit Umbruch, Zoom und Ausblenden);
* ⌨️ Viele Tastenkürzel für Fuzzy-Suche und schnelle Aktionen;
* 📜 Das Betriebsmenü enthält: Container betreten, Logs ansehen, Image löschen, Container starten und mehr.

### Übersicht der Tastenkürzel

| Tastenkürzel | Funktionsbeschreibung |
|----------|---------------------|
| `tab`/`ctrl-s` | Zwischen Container- und Image-Ansicht wechseln |
| `enter` | Betriebsmenü öffnen |
| `ctrl-w` | Umbruch im Vorschaufenster umschalten |
| `ctrl-r` | Größe des Vorschaufensters umschalten / ausblenden |
| `↑ / ↓` | Auswahl nach oben / unten |

### Verwendung

```bash
x docker fz
```

![3](/de/image/mod/docker.1_3.webp)

Standardmäßig öffnet sich die Container-Ansicht; mit dem Tastenkürzel `ctrl-s` wechselst du zur Image-Ansicht.

![4](/de/image/mod/docker.1_4.webp)

### Empfohlene Einsatzszenarien

* Wenn du viele Container und Images verwaltest und zügig zu bestimmten Ressourcen finden willst;
* Wenn du dir die Container-ID nicht gemerkt hast, wohl aber den Namen oder den Port;
* Wenn du Start, Stop und Delete direkt in der Kommandozeile erledigen willst, ohne die Oberfläche zu verlassen;
* Wenn du Container-Details oder Image-Metadaten für eine Update-Entscheidung brauchst.

### Warum lohnt es sich?

Im Vergleich zu `xd ps` oder `xd images` bietet `fz` ein vollständigeres interaktives Erlebnis und erledigt mehr alltägliche Aktionen ganz ohne GUI – ideal für Nutzer auf mittlerem bis fortgeschrittenem Niveau.


## 3. Terminal-GUI: `xd lz`

`xd lz` ruft den Befehl [lazydocker](https://github.com/jesseduffield/lazydocker) auf. Lazydocker ist ein vollwertiges grafisches Terminalwerkzeug zur Verwaltung von Docker-Ressourcen wie Containern, Images, Netzwerken und Volumes.

Ausführungsweise:

```bash
xd lz
```

Äquivalent zu einem direkten Aufruf von:

```bash
lazydocker
```

![5](/de/image/mod/docker.1_5.webp)

### Funktionen

* Geteilte Anzeige von Containern, Images, Netzwerken, Logs und weiteren Modulen;
* Unterstützt Log-Ansicht, Statusüberwachung und Ressourcenanalyse;
* Intuitive Bedienung, geeignet für Einsteiger und Nutzer, die grafische Oberflächen gewohnt sind.

### Geeignete Szenarien

* Beobachten von Laufzeit-Logs der Container oder der Ressourcennutzung;
* Fehlersuche bei Netzwerkproblemen von Containern;
* Umfassende Überwachung von Ressourcen über mehrere Module hinweg.

Der Unterschied zu `xd fz`: `lz` legt mehr Wert auf "durchgehende Beobachtung" und die "Sicht auf den ganzen Stack" – geeignet für Nutzer, die ein umfassenderes Statusbild brauchen.


## 4. Zusammenfassung: Wie lassen sich die Befehle am besten kombinieren?

`x docker` deckt die gesamte Bandbreite von der Kommandozeile über die interaktive Oberfläche bis zur grafischen Oberfläche ab. Wähle je nach Bedarf und Terminalumgebung flexibel:

| Befehl | Hauptzweck | Empfohlenes Szenario |
|---------|-------------|---------------------|
| `x docker ps` | Container-Status ansehen | Schnell laufende Container abfragen, in Skripten einsetzen |
| `x docker images` | Lokale Images ansehen | Images aufräumen, Versionen vergleichen, Text filtern |
| `x docker fz` | Effiziente interaktive Ressourcenverwaltung | Tägliches Hauptwerkzeug, geeignet für Nutzer mit vielen Containern |
| `x docker lz` | GUI-Ansicht und -Verwaltung | Logs beobachten, Status diagnostizieren, Ressourcen visuell einteilen |

Praktische Empfehlungen für den Workflow:

* Tägliche interaktive Arbeiten: Nutze die interaktive Oberfläche von `x docker fz`, um Container-Ressourcen schnell zu durchsuchen und zu verwalten.
* Stapelabfragen und Aufräumarbeiten in Skripten: Nutze `x docker ps/images` für automatisierte Verarbeitung.
* Statusüberwachung und Loganalyse: Mit `x docker lz` siehst du Laufzeitstatus und Container-Logs schnell ein und diagnose schneller.


Mit dem `x docker`-Werkzeugkasten steigerst du nicht nur die Effizienz bei der Container-Ressourcenverwaltung, sondern vereinheitlichst auch die Einstiegspunkte für die Bedienung und verbesserst das Erlebnis im Terminal. Genau das ist auch das Kernziel von `x-cmd`: **mit weniger Befehlen mehr erreichen; in mehr Umgebungen ein konsistentes Bedienerlebnis bewahren.**
