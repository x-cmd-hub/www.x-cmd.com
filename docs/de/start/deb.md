---
url: /de/start/deb.md
---

# x-cmd DEB-Paket-Bauvorgang

Damit die Debian-Community und die prüfenden Entwickler (Maintainer / Sponsoren) ein klareres Bild vom aktuellen Verpackungsstatus von `x-cmd` bekommen, hier der vollständige Ablauf, mit dem wir eigenständige, verteilbare `.deb`-Pakete bauen.

Da `x-cmd` ein reines Shell-Werkzeug ist, verwenden wir derzeit ein direktes Buildverfahren auf Basis von `dpkg-deb`. Vor allem dient dieser Ablauf dazu, auf unserer offiziellen Website standardisierte Binär-Installationspakete anzubieten.

Hier sind die einzelnen Build-Schritte:

### 1. Quellcode und Build-Verzeichnis vorbereiten

Zuerst holen wir das aktuellste `x-cmd`-Quellpaket. In der Build-Umgebung legen wir ein eigenes Build-Wurzelverzeichnis an und halten uns strikt an den Linux Filesystem Hierarchy Standard (FHS), um die passende Verzeichnisstruktur (etwa `usr/bin/`) aufzubauen, und legen dann die Shell-Skripte und die zugehörigen Ressourcen an die passenden Zielpfade.

### 2. Kern-Metadaten konfigurieren (`DEBIAN/control`)

Im Build-Wurzelverzeichnis erzeugen wir das Verzeichnis `DEBIAN` und schreiben die wichtigste Datei `control`. Diese Datei deklariert die grundlegenden Informationen von `x-cmd` im Detail, darunter:

* **Package**: Paketname und Versionsnummer.
* **Architecture**: Da es sich bei den reinen Shell-Skripten um etwas Plattformübergreifendes handelt, ist die Architektur auf `all` gesetzt.
* **Depends**: Deklariert streng die benötigten Laufzeitabhängigkeiten (etwa `bash` und nötige Systemwerkzeuge), damit bei der Installation über APT die Abhängigkeiten sauber aufgelöst werden.

### 3. Lifecycle-Skripte konfigurieren (`DEBIAN/postinst` und `postrm`)

Damit Installation und Deinstallation reibungslos laufen, schreiben wir die passenden Hook-Skripte:

* **`postinst`**: Wird nach dem Entpacken des Pakets ausgeführt und dient dazu, Umgebungsvariablen zu initialisieren oder nötige Rechte einzurichten.
* **`postrm`**: Stellt sicher, dass beim Deinstallieren die Systemumgebung in den ursprünglichen Zustand zurückversetzt wird und ungenutzte Reste der Konfiguration aufgeräumt werden.

### 4. Standarddateien hinzufügen (`DEBIAN/changelog` und `copyright`)

Wir wissen um die Bedeutung von Open-Source-Konformität und Versionsnachverfolgung. Deshalb pflegen wir im Verzeichnis `DEBIAN/` gleichzeitig:

* **`changelog`**: Zeichnet die Versionshistorie und die zentralen Änderungen auf.
* **`copyright`**: Deklariert klar die Open-Source-Lizenz von `x-cmd` und die Inhaberschaft am Code-Copyright und stellt damit die Einhaltung der grundlegenden Standards der Open-Source-Community sicher.

### 5. Sicheren Build ausführen (`dpkg-deb`)

Wenn alle Dateien und Metadaten bereit sind, verwenden wir für das endgültige Packen den folgenden Befehl:

```bash
dpkg-deb --root-owner-group --build x-cmd
```

### 6. Compliance-Selbstprüfung ausführen (`lintian`)

Nachdem das fertige Binärpaket erzeugt ist, scannen wir es routinemäßig mit Debians offiziellem Werkzeug zur Qualitätsprüfung:

```bash
lintian x-cmd.deb
```

Wir beheben die von `lintian` ausgegebenen Warnungen und Fehler iterativ, damit Paketstruktur und Syntax den Standards entsprechen.
