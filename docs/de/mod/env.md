---
url: /de/mod/env.md
---
# x env

Pakete, Laufzeitumgebungen von Programmiersprachen und CLI-Werkzeuge in der Benutzerumgebung verwalten, mit Unterstützung für Versionsumschaltung, temporäre Nutzung, Umgebungsvariablen-Injektion und Speicherbereinigung


::: tip
Geben Sie den Befehl `x env use` ein, um die interaktive App des env-Moduls zu verwenden.
:::


## Beispiele

Die interaktive App verwenden, um Pakete anzuzeigen und herunterzuladen

```sh
x env
```

Alle verfügbaren Versionen von node auflisten

```sh
x env ls -a node
```

Die Standardversion von node in der aktuellen Shell-Sitzung verwenden

```sh
x env try node
```

Die Standardversion von node in der aktuellen Benutzerumgebung einrichten

```sh
x env use node
```

Installierte Software mit einer interaktiven App entfernen

```sh
x env gc
```

Die Datei helloworld.js mit node v18.12.0 ausführen

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## Einführung



Das `env`-Modul baut auf dem `pkg`-Modul (X's Paketverwaltung) auf. Es ist ein Werkzeug zur Verwaltung von Entwicklungsumgebungen und Abhängigkeiten, das global die Versionen und Umgebungen aller über `x` heruntergeladenen Software, Plugins und Sprachen verwaltet.



Wir haben festgestellt, dass die meisten gängigen Werkzeuge zur Umgebungsverwaltung auf bestimmte Sprachen zugeschnitten sind, etwa nvm für node, rvm für Ruby, pyenv für Python und so weiter. Für verschiedene Sprachen braucht man verschiedene Werkzeuge, was zusätzlichen Aufwand bedeutet und die Lernkurve erhöht.



In diesem Zusammenhang haben wir ein eigenes Modul zur Umgebungsverwaltung entwickelt. Mit `env` können Entwickler mehrere Sprachen und über `x` heruntergeladene Software gleichzeitig verwalten. Es erlaubt einen einfachen Wechsel der Umgebungskonfiguration zwischen Projekten, sorgt für die Isolierung der Projekte voneinander und erleichtert das Teilen von Projektabhängigkeiten.



Bei der Umsetzung des `env`-Moduls haben wir uns nicht nur an den gängigen Werkzeugen zur Umgebungsverwaltung orientiert, sondern auch darauf, wie sich verschiedene Versionen im nicht-globalen Kontext schnell nutzen und wechseln lassen, und wir binden die Module `advise` und `tui` ein, um die Bedienung zu verbessern.



## Umsetzung globaler und nicht-globaler Umgebungen



**Globale Umgebung:**

Wir verwenden symbolische Links, damit die Umgebung in der aktuellen und in künftigen Sitzungen verwendet wird. Du kannst sie mit `x env use {candidate}` oder `x env use {candidate}={version}` verwenden.



**Nicht-globale Umgebungen:**
1. Die erste Art der nicht-globalen Umgebung fügt Umgebungsvariablen hinzu, die nur in der aktuellen Sitzung wirken. Du kannst sie mit `x env try {candidate}` oder `x env try {candidate}={version}` verwenden.
2. Die zweite nicht-globale Variante ist auf ein Projekt oder eine Datei bezogen und verwendet eine bestimmte Umgebung nur beim Ausführen dieses Projekts oder dieser Datei. Sie arbeitet mit Aufzeichnen und Wiederherstellen. Du kannst sie mit `x env exec {candidate}={version} -- {command}` verwenden.
3. Zusätzlich bieten wir eine nicht-globale Möglichkeit, Umgebungsvariablen in Funktionen zu injizieren. Du kannst sie mit `x {candidate}` verwenden.



## Ähnliche Lösungen (in drei Gruppen eingeteilt)


- **Keine Sonderrechte nötig, Installation im Benutzerverzeichnis:**
   - Beispiele:
      1. `pkg/env` von `x-cmd`
      2. [asdf](https://github.com/asdf-vm/asdf)
      3. [scoop](https://github.com/ScoopInstaller/Scoop)
   - Vorteile:
      1. Kein root und keine besonderen Rechte nötig, was die Systemsicherheit deutlich verbessert.
      2. Beschränkt auf den aktuellen Benutzer oder sogar nur auf die aktuelle Shell-Sitzung, was die Systemstabilität erhöht.
      3. Mehrere Versionen und Softwarekombinationen können nebeneinander bestehen.
   - Nachteile:
      1. Bei mehreren Benutzern muss dieselbe Software für jeden Benutzer separat installiert werden, was mehr Speicher belegt. `pkg/env` kann zusätzliche Abläufe anbieten, um bei gleichzeitigem Erhalt der Sicherheit ein gewisses Maß an Sharing zu ermöglichen.
      2. Manche Software verliert durch den Verzicht auf Systembibliotheken und bestimmte Systeme an Performance oder Bedienkomfort.
      3. Beim Kompilieren werden relative Pfadabhängigkeiten verwendet, was Anpassungen für klassische Software mit dynamisch gelinkten Bibliotheken erfordert und unbekannte Fehler verursachen kann.
   - Ergänzende Vorteile gegenüber Scoop und Asdf:
      - Läuft in ash und dash, ist also mit Alpine kompatibel.
      - Auf Downloads aus chinesischen Netzen optimiert.
      - Bietet weitere spezielle Vorteile in der Kombination mit anderen x-cmd-Modulen.
   - Deshalb haben wir diese beiden Module eingeführt, damit du asdf und scoop schnell installieren und nutzen kannst; die Befehlsvervollständigung ist mit dabei.
      1. asdf - Klicke, um unsere Arbeit am asdf-Modul zu sehen.
      2. scoop: Bemerkenswert ist, dass scoop in PowerShell geschrieben ist. Du kannst Windows-ähnliche Software mit dem scoop-Modul direkt in WSL oder gitbash installieren.


- **Der Manager selbst braucht Privilegien bei der Installation, die Software-Installation nicht:**
  1. chocolatey
     - Wir bieten das Modul `choco` an, als Hommage an den ersten Windows-Paketmanager, den ich benutzt habe (2016).
  2. nix, guix, brew:
     - Nix, Guix und Brew sind sehr erfolgreiche und einflussreiche Lösungen, und x-cmd wird weiterhin von ihnen lernen.
     - Bessere Nutzungserfahrung in der China-Region durch das [proxy-Modul](/de/mod/proxy.md).
     - Einheitliche Namen für gängige Pakete durch das [install-Modul](/de/install/.md), was Nutzern über Systemgrenzen hinweg die Sorge nimmt.


- **Mitgelieferte Paketmanager des Systems (Installation braucht Privilegien):**
   - apk, apt, dnf, yum
   - pacman, msys2
   - port/macport
   - apk
   - Wir planen, diese Lösungen zu untersuchen. Wie oben erwähnt, unterstützen wir dich beim Einsatz des [proxy-Moduls](/de/mod/proxy.md) und des [install-Moduls](/de/install/.md) für ein besseres Erlebnis.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x env try](/de/mod/env/try.md) | Das angegebene Paket in der aktuellen Shell-Sitzung temporär verwenden. Unterstützt von `x pkg try`. |
| [x env untry](/de/mod/env/untry.md) | Das angegebene Paket aus der aktuellen Shell-Sitzung entfernen. Unterstützt von `x pkg untry`. |
| [x env use](/de/mod/env/use.md) | Das angegebene Paket zur Benutzerumgebung hinzufügen. Unterstützt von `x pkg use`. |
| [x env unuse](/de/mod/env/unuse.md) | Das angegebene Paket aus der Benutzerumgebung entfernen. Unterstützt von `x pkg unuse`. |
| [x env upgrade](/de/mod/env/upgrade.md) | Pakete in der Benutzerumgebung auf die Version 'default' aktualisieren. Unterstützt von `x pkg upgrade`. |
| [x env boot](/de/mod/env/boot.md) | Entsprechende Umgebungsvariablen in die angegebene pkg-Anwendung einfügen. Beispielsweise JAVA_HOME von java |
| [x env unboot](/de/mod/env/unboot.md) | Die vom Befehl `env boot` eingefügten Umgebungsvariablen löschen |
| [x env gc](/de/mod/env/gc.md) | Deinstalliert das angegebene Paket (falls vorhanden), ohne aktive Pakete oder Abhängigkeiten zu beeinträchtigen, und entfernt anschließend verwaiste Pakete, um Speicherplatz freizugeben. |
| [x env --app](/de/mod/env/--app.md) | Die interaktive App verwenden, um Pakete anzuzeigen und zu installieren |
| [x env ls](/de/mod/env/ls.md) | Kandidatenversionen auflisten, die verwendet werden oder verfügbar sind |
| [x env ll](/de/mod/env/ll.md) | Alle Softwarepakete und ihre Klassifikationen anzeigen |
| [x env la](/de/mod/env/la.md) | Alle verfügbaren Versionen des angegebenen Pakets auflisten |
| [x env depend](/de/mod/env/depend.md) | Paketabhängigkeiten prüfen |
| [x env which](/de/mod/env/which.md) | Pfad der Show des Pfads installierter Befehle anzeigen |
| [x env exec](/de/mod/env/exec.md) | Die ausführbare Datei mit der angegebenen pkg-Anwendung ausführen |
| [x env var](/de/mod/env/var.md) | Umgebung sichern oder wiederherstellen |
