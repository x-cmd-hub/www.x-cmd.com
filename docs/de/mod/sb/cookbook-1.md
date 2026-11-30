---
url: /de/mod/sb/cookbook-1.md
---

# x sb - Plattformübergreifende Sandbox mit minimalen Rechten in der Praxis

In moderner Softwareentwicklung und im Betrieb sind Sicherheit und Isolation zwei unvermeidbare Themen. Ob Frontend-Entwickler beim Debuggen von Skripten oder Backend-Ingenieure beim Ausführen unbekannter Befehle in Produktionsumgebungen – wir brauchen immer eine Möglichkeit, **die Privilegiengrenzen von Programmen einzuschränken** und so versehentlichen oder böswilligen Zugriff auf Netzwerke, Dateisysteme oder Terminal-Geräte zu verhindern.

Üblicherweise nutzen Entwickler dafür **Docker-Container** zur Umgebungsisolation. Docker ist aber im Kern eine schwergewichtige Virtualisierungstechnik – für das vorübergehende Ausführen kleiner Skripte oder einmaliger Befehle viel zu umständlich. Moderne Sprachen wie **Deno** bringen zwar eingebaute Sandbox-Modelle mit einer Berechtigung auf Abruf mit, sie sind aber auf bestimmte Ökosysteme beschränkt und nicht universell einsetzbar.

::: info
x sb ist genau für dieses Szenario gedacht. Es ist ein plattformübergreifender Sandbox-Ausführer mit minimalen Rechten, der auf macOS und Linux läuft und jedem Befehl oder Skript sichere Isolation bietet. Seine Leitidee lautet: Programme erhalten nur die minimalen Rechte, die sie zur Erfüllung ihrer Aufgaben brauchen, und vermeiden so überprivilegierte Zugriffe
:::

## Praktische Anwendungsszenarien und Beispiele

Hier sind typische Anwendungsbeispiele für `x sb` im Zusammenspiel mit echten Arbeitsabläufen.

### 1. Böswillige oder unbekannte Skripte vom Netzwerkzugriff abhalten

Wenn du Drittanbieter-Skripte in Produktionsumgebungen ausführst, ist Datenabfluss das größte Risiko. Mit `x sb` blockierst du den Netzwerkzugriff mit einem Schlag:

```bash
x sb airrun python suspicious.py
```

Selbst wenn das Skript `requests.get()` oder `curl`-Befehle enthält, werden sie von der Sandbox abgefangen.

### 2. Dateizugriffe von Skripten im Nur-Lese-Modus prüfen

Beim Testen eines neuen Werkzeugs macht man sich Sorgen, dass es Systemdateien verändert. In dem Fall kannst du `editrun` verwenden:

```bash
x sb editrun bash install.sh
```

Versucht das Skript `touch /etc/test.conf` oder `rm -rf /tmp/*` auszuführen, schlägt es fehl. Besonders nützlich ist das bei Sicherheitsaudits oder in CI/CD-Umgebungen.

### 3. Entwicklerwerkzeuge innerhalb von Sicherheitsgrenzen ausführen

Manchmal sollen Skripte Projektdateien lesen dürfen, aber nicht auf das ganze System zugreifen. Zum Beispiel beim Ausführen von Code-Prüfwerkzeugen in Frontend-Projekten:

```bash
x sb --pwd eslint .
```

An diesem Punkt kann ESLint nur auf das aktuelle Verzeichnis zugreifen und weder das Benutzerverzeichnis noch andere sensible Pfade lesen.

### 4. Befehlen den Zugriff auf das Benutzerverzeichnis beschränken

Manche Befehle lesen implizit `~/.ssh` oder `~/.gitconfig`. Über `--home` steuerst du die Rechte präzise:

```bash
# Zugriff auf das Benutzerverzeichnis erlauben
x sb --home git status

# Zugriff auf das Benutzerverzeichnis verweigern
x sb git status
```

So verhindert die Sandbox, dass SSH-Schlüssel versehentlich nach außen gelangen.

### 5. Alternative zu leichtgewichtigen Docker-Einsätzen

Für einzelne Aufgaben ist Docker zu schwer. `x sb` kann einige leichtgewichtige Anforderungen ersetzen. Zum Beispiel Befehle vorübergehend mit allen Netzwerk- und Dateisystem-Schreibzugriffen blockiert auszuführen:

```bash
x sb stdiorun node -e "console.log(process.platform)"
```

::: tip
Verglichen mit `docker run --rm ...` ist dieser Weg direkter und effizienter
:::

## Designprinzipien und Plattform-Implementierung

`x sb` nutzt auf den verschiedenen Plattformen die jeweiligen Sicherheitsmechanismen:

::::ul
:::li macOS
Basiert auf `sandbox-exec`, wobei temporäre Profildateien dynamisch erzeugt werden. Bei jedem Befehl wird ein minimiertes Regelprofil geladen, das den Zugriff des Prozesses auf Netzwerke, Dateisysteme und TTYs einschränkt
:::

:::li Linux
Verwendet `pledge`, um eine Laufzeitumgebung mit minimalen Rechten zu simulieren, und steuert damit den Umfang der Systemaufrufe, um eine ähnliche Wirkung zu erzielen
:::

:::li Plattformübergreifender Fallback
Bei nicht unterstützten Systemen kannst du die Umgebungsvariable `___X_CMD_SB_RUN_ANYWAY=1` setzen, um den Sandbox-Mechanismus zu überspringen. Das gibt allerdings einen Teil des Schutzes auf und eignet sich nur zum Testen
:::
::::

Diese Umsetzung bedeutet, dass `x sb` nicht von Containern abhängt, keinen Daemon braucht, einen äußerst geringen Aufwand beim Aufruf hat und **fast so leichtgewichtig ist wie das direkte Ausführen von Befehlen**.

## Privilegienmodell und Parametersteuerung

`x sb` orientiert sich an Denos Privilegienphilosophie und steuert die Capability-Grenzen über explizite Parameter:

::::ul
:::li `--net`
Netzwerkzugriff erlauben
:::

:::li `--tty`
Interaktives TTY erlauben
:::

:::li `--pwd`
Zugriff auf das aktuelle Arbeitsverzeichnis erlauben
:::

:::li `--home`
Zugriff auf das Benutzerverzeichnis erlauben
:::

:::li `--ws`
Zugriff auf das Arbeitsverzeichnis erlauben (der nächste Pfad, der `.x-cmd` enthält)
:::

:::li `--all`
Zugriff auf das gesamte Dateisystem erlauben
:::

:::li `--allrx`
Im Dateisystem nur Lesen und Ausführen erlauben
:::
::::

Dieses Design erlaubt es, Rechte auf **Whitelist-Art** zu öffnen, und stellt sicher, dass Skripte standardmäßig in minimaler Isolation laufen.

## Unterbefehls-Modi

Um sich besser an die tatsächlichen Anwendungsfälle anzupassen, stellt `x sb` außerdem drei vordefinierte Modi bereit:

::::ul
:::li `airrun`
Zugriff auf das lokale Dateisystem und das TTY erlauben, aber den Netzwerkzugriff blockieren
:::

:::li `editrun`
Nur-Lese-Modus, blockiert alle Schreib- und Löschoperationen im Dateisystem
:::

:::li `stdiorun`
Strengster Modus, behält nur die Standardein- und -ausgabe und blockiert Netzwerk- sowie Dateisystemänderungen
:::
::::

Mit diesen Modi kannst du schnell eine typische Isolationsumgebung wählen, ohne Parameter manuell kombinieren zu müssen.

## Abwägung zwischen Sicherheit und Effizienz

`x sb` ist nicht dafür gedacht, Docker zu ersetzen, sondern als **leichtgewichtiges Sicherheitswerkzeug**. Seine Vorteile:

- **Geringer Overhead**: Keine Images, kein Daemon, minimale Startlatenz
- **Plattformübergreifend**: Läuft unter macOS genauso wie unter Linux
- **Minimale Rechte**: Standardmäßig alles verboten, Freigabe nur ausdrücklich
- **Flexibel**: Feingranulare Parameter und voreingestellte Modi stehen beide zur Verfügung

Im DevOps-Workflow eignet es sich besonders für:

- Audits von Drittanbieter-Skripten
- Tests neuer Werkzeuge
- Absicherung von CI/CD-Umgebungen
- Verhinderung überprivilegierter Zugriffe von Befehlen auf Benutzerdaten

## Zusammenfassung

`x sb` bietet Entwicklern einen **einfachen, universellen und günstigen Mechanismus zur Ausführung in einer Sandbox**. Es übernimmt Denos Privilegienphilosophie und verbindet sie mit den Isolationsideen von Docker, setzt beides aber auf leichtgewichtigere Weise um.

Im täglichen Entwicklungs- und Betriebsalltag kann `x sb` als zusätzliche Sicherheitsschicht dienen: Selbst wenn ein Skript Probleme hat, lassen sich die Risiken innerhalb der Privilegienisolation minimieren.

Für Teams, die **Sicherheit, Effizienz und Plattformkompatibilität** gegeneinander abwägen wollen, ist `x sb` zweifellos ein Werkzeug, das in die Werkzeugkiste gehört.
