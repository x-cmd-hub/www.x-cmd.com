---
url: /de/start/pkg-management.md
---

# X-CMD PKG: Einführung und Vergleich

Neben der vollen Nutzung der Leistungsfähigkeit von POSIX Shell, AWK und einer ganzen Reihe von Unix-Vorinstallierten-Werkzeugen setzen X-CMD-Module zahlreiche starke externe Werkzeuge ein (wie jq, yq, jj, fzf usw.).

Wir wollen den Download und die Installation dieser externen Werkzeug-Abhängigkeiten direkt auf sichere Weise und mit möglichst geringer Umgebungswirkung lösen; statt die Installation dieser Abhängigkeiten den Nutzern zu überlassen - und erst recht den root-Nutzern damit Umstände zu machen.

Während der Entwicklung der letzten drei Jahre wurden mehrere verbreitete Lösungen recherchiert. Die folgenden Vergleiche sollen nicht zeigen, welche Lösung besser oder schlechter ist, sondern nur die Design-Philosophie und die einschlägigen Szenarien von pkg vorstellen.

## Merkmale und Design-Philosophie von [`x pkg`](/de/pkg/.md)

<!-- > [pkg-Metadaten](/de/pkg/meta.md) · [pkg-Softwarequellen](/de/pkg/source.md) · [pkg-Implementierungsdetails](/de/pkg/impl.md) -->

::::ul
:::li Plattformübergreifende Unterstützung
Verfügbar unter Windows, Linux, MacOS (Unterstützung für BSD-artige Systeme ist später geplant)
:::

:::li Schlanke Zahl an pkg und Versionen
Das spart Aufwand für mehr Supply-Chain-Überwachung:

- Die Zahl so klein wie möglich halten und dabei gängige Entwicklungs- und Systemadministrationsszenarien abdecken
- Die Zahl der Softwareversionen so klein wie möglich halten und dabei aktiv gepflegte gängige Versionen abdecken
- Software und Versionen, die pkg nicht abdeckt, werden durch die Einbindung anderer Ökosysteme abgedeckt
:::

:::li Overhead reduzieren
Weniger Overhead bei Downloadgröße, Ladezeit und Startzeit
:::

:::li Umgebungsänderungen minimieren
Änderungen an der Umgebung so gering wie möglich halten; wenn Änderungen unvermeidbar sind, sie ausdrücklich benennen, um Überraschungen zu vermeiden, die zu Fehlern führen können (No surprise).
:::
::::

## [`x pkg`](/de/pkg/.md) vs. System-Paketmanager

System-Paketmanager sind apt, dnf/yum, pacman usw., also die Paketmanager, die die Distributoren des Betriebssystems mitbringen.

::::ul
:::li Vorteile der System-Paketverwaltung
1. Relativ stabil und zuverlässig, mit der höchsten Integration in das Betriebssystem
2. x-cmd hat die tägliche Nutzung bereits in Form von Modulen erweitert: [apt](/de/mod/apt.md)/[yum](/de/mod/yum.md)/[dnf](/de/mod/dnf.md)/[pacman](/de/mod/pacman.md)
:::
::::

### Grenzen der System-Paketverwaltung

::::ul
:::li Erfordert Root-Rechte
- In produktiven Betriebsszenarien sind Root-Rechte manchmal nicht verfügbar oder werden nicht empfohlen
- Das Update von Software A kann nebenbei eine Reihe von Systemabhängigkeiten B, C, D aktualisieren, und diese Abhängigkeits-Updates können bestehende Software fehlerhaft machen - mehr Variablen, die die Systemstabilität stören
- In Betriebsszenarien wurden Softwareprobleme beobachtet, die durch Systemabhängigkeits-Updates ausgelöst wurden; sie traten leider während Auslieferung oder beim Kundendemo auf
- Es lohnt nicht, wegen jq, fzf oder traceroute Systemabhängigkeiten zu verändern und dabei Risiko einzugehen
- Hohes Risiko führt zu niedriger Arbeitseffizienz
:::

:::li Veraltete Systemversionen
Nehmen wir fzf als Beispiel: Die neueste Version am 9. Oktober 2024 ist <u>0.55.0</u>:

| System | fzf-Version |
|--------|-------------|
| ubuntu 22.04 (LTS, unterstützt bis 2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- Updates für verschiedene Software in unterschiedlich positionierten Systemdistributionen sind das Ergebnis von Abwägungen zwischen Szenario-Positionierung und Release-/Review-Kosten
- Unterschiedliche Nutzungsszenarien brauchen unterschiedliche, jeweils am besten geeignete Installationsmethoden; dieser Vielfalt Rechnung zu tragen bringt Nutzungskosten mit sich - [x install](/de/install/.md) ist genau da, um diese Kosten zu senken
- Zu alte Softwareversionen senken die Arbeitseffizienz und lassen Nutzer bekannte Fehler erneut erleben
- Inkonsistenz führt zu vielen potenziellen Fehlern und Nutzungsproblemen: nicht unterstützte Parameter in Zwischenschritten von Skripten, unbekannte Parameterfehler, die Nutzer treffen, schwer reproduzierbare Ausfälle durch abgelaufene Parameter
:::
::::

### Zusammenfassung

Die Details der genannten Werkzeuge sind nicht der Ort, an dem du bei der Arbeit Zeit verlieren willst. x-cmd pkg kann, indem es einfach Platz im HOME-Verzeichnis belegt:

- Die Werkzeugversionen zu einem Zeitpunkt konsistent halten
- Neuere Versionsfunktionen unter sicheren Bedingungen nutzen
- Bekannte Fehler alter Versionen weitestgehend vermeiden

## [`x pkg`](/de/pkg/.md) vs. nix | brew

1. Unter Windows nicht verfügbar
2. Zur Nutzung wird zwar kein root benötigt, zur Installation aber schon
3. Betriebspersonal hat keine Root-Rechte oder wird angewiesen, root möglichst wenig zu nutzen, um die Auswirkungen auf Systemabhängigkeiten zu verringern; von daher kommt es in den Zielumgebungen des Betriebs naturgemäß nicht in Frage, nix und brew zu installieren
4. Der Installations-Overhead ist ziemlich groß und für kleine Container nicht geeignet

## [`x pkg`](/de/pkg/.md) vs. [pixi](/de/mod/pixi.md) | [asdf](/de/mod/asdf.md) | [pkgx](/de/mod/pkgx.md)

| Merkmal | pixi | [`x pkg`](/de/pkg/.md) | asdf |
| --- | --- | --- | --- |
| Entwicklungssprache | rust | posix shell | bash |
| Komprimierte Release-Größe und Abhängigkeiten | 10MB | weniger als 1.5MB | 3.3MB |
| Software gesamt | 30000+ | 600+ | 800+ |
| alpine-Container | Viele gängige Werkzeuge laufen nicht | Alle laufen, bis auf wenige Werkzeuge | Läuft nicht, benötigt bash und git |
| Ökosystem-Pflege | conda, kommerziell und Community | x-cmd-Team | Community |

### Vergleichs-Anmerkungen

::::ul
:::li Alpine-Indikator
- Für Nutzer, die intensiv Alpine-Container einsetzen, ist die Anwendbarkeit innerhalb von Alpine-Containern eine zentrale Design-Kennzahl
- Grundsätzlich sollten Container-Nutzer nicht direkt in Container hineinlaufen, um dort zu arbeiten; in realen Test- und Entwicklungsszenarien lässt sich diese Notwendigkeit jedoch kaum vermeiden
:::

:::li Pixi
- Pixi basiert auf dem conda-Ökosystem: große Menge, hohe Qualität
- Mit Rust entwickelt: ausgezeichnet bei Größe, Startgeschwindigkeit und Benutzererlebnis
- Pixis größtes aktuelles Problem ist, dass viele gängige Werkzeuge unter Alpine nicht nutzbar sind (etwa jq)
- Das conda-Ökosystem ist auf OpenBSD, FreeBSD, NetBSD nicht verfügbar; das war und ist immer das Ziel von x-cmd pkg
- x-cmd sieht pixi derzeit als Ergänzung zu pkg: einige x-cmd-Module nutzen Werkzeuge von pixi, etwa [btop](/de/mod/btop.md) und [htop](/de/mod/htop.md); diese Pakete und Werkzeuge werden in x-cmd pkg nicht eingeführt
:::

:::li pkgx
- Tolles Werkzeug, angestoßen vom Entwickler von Brew, mit Typescript entwickelt
- Rund 1500+ Pakete insgesamt
- Größtes Problem: unter Windows und Alpine nicht einsetzbar
- Liefert ein pkgx-Modul, das interessierten Nutzern hilft, schnell zu installieren und zu aktivieren, ergänzt um eine TUI
:::
::::

### Komplementarität zu den genannten Ökosystemen und Entwicklungsrichtlinien

Die Software in diesem Abschnitt liegt hinsichtlich Ziel-Szenarien und Design-Philosophie x-cmd pkg am nächsten. Künftige Entwicklungsrichtlinien:

1. Den Umfang der pkg-Verwaltung begrenzen; Software, die von pixi/conda und pkgx vollkommen abgedeckt wird, wird von pkg unter der Voraussetzung von Punkt 2 unten nicht eingeführt
2. Die Auswahlkosten für Nutzer senken:
   - [x install](/de/install/.md) stärken, Werkzeug-/Paketnamen vereinheitlichen, alle Installationsmethoden auf einen Blick
   - Durch Modulverpackung die besten, schnellsten und sichersten Nutzungsmethoden umfassend bewerten und nutzen
   - Es sei denn, es gibt bedeutende Faktoren wie Auswirkungen auf die Systemumgebung oder Sicherheit, sollten Nutzer nicht grübeln müssen, ob Paket xx mit pkg, pixi oder pkgx besser bedient ist

### asdf

**Mit asdf als bereits glänzendem Vorbild: Warum entwickeln wir x-cmd pkg überhaupt**

::::ul
:::li Bash-Abhängigkeit
asdf ist in bash entwickelt und benötigt bash in der Umgebung
:::

:::li Git-Abhängigkeit
Die Installation von asdf hängt von git ab:

- asdf richtet sich an Entwicklungsszenarien, deshalb ist die technische Entscheidung für git absolut nachvollziehbar
- x-cmd setzt dagegen Betriebsszenarien voraus:
  - Auf Betriebsmaschinen ist git selten vorinstalliert - die vorausgesetzte minimale Umgebung ist ein Alpine-Image
  - 2022 fand sich weder eine portable git-Lösung noch eine ausgereifte Alternative - bis das jj-Projekt und das pixi-Projekt aufkamen; heute löst der [asdf-Modul](/de/mod/asdf.md) das git-Abhängigkeitsproblem auf dieser Grundlage
  - Um ein Werkzeug von möglicherweise weniger als <u>1MB</u> zu installieren, <u>40MB+</u> git herunterzuladen und zu installieren, dieser Overhead ist ziemlich groß
:::

:::li Netzwerkprobleme
Die Metadaten von asdf werden über git verwaltet, und die Download-Adressen vieler Softwarepakete liegen außerhalb Chinas; daher lässt sich das Netzwerk für die China-Region nur schwer beschleunigen.
:::
::::

**x-cmd bietet den [asdf-Modul](/de/mod/asdf.md)**, um das Nutzungserlebnis von asdf zu verbessern

1. Bietet eine TUI, damit Nutzer Pakete/Werkzeuge interaktiv durchsuchen und installieren können
2. Wenn die lokale Umgebung kein git hat, nutzt x-cmd pkg, um jj herunterzuladen und damit die git-Abhängigkeit von asdf zu ersetzen:
   - jj wird nicht installiert, um die Umgebungswirkung gering zu halten
   - Wenn du jj direkt in der aktuellen Umgebung nutzen willst, kannst du `x env try jj` verwenden; wenn du es im aktuellen Benutzerbereich installieren willst, kannst du `x env use jj` verwenden
3. Sobald das asdf-Modul aktiviert ist, lädt x-cmd die asdf-Konfiguration automatisch; Nutzer müssen den asdf-Startcode in den Shell-Konfigurationsdateien nicht mehr selbst verwalten

**Der einzigartige Wert von asdf**

Die interne Implementierung von asdf nutzt nvm/rbenv/pyenv, daher erkennt es deren Konfigurationsdateien:

- Diese Werkzeuge haben eine große Zahl von Entwickler-Nutzern angezogen
- Das env-Werkzeug von x-cmd ist mit solchen Konfigurationsdateien nicht kompatibel; asdf wird ein sorgenfreies und effektives All-in-One-Werkzeug sein
- Derzeit nutzt x-cmd die Pakete und Werkzeuge von asdf außer im asdf-Modul nicht

:::details Weitere Nutzungswege {open}
1. Nutze direkt `x install asdf`, um asdf zu installieren
2. Wenn der Umgebung das von asdf benötigte git fehlt, installiert x-cmd git über sein eigenes Paketverwaltungssystem, ohne die globale Umgebung zu beeinflussen
3. Es gibt ein eigenes asdf-Modul: Nutze direkt `x asdf` - ist das asdf-Modul lokal nicht verfügbar, löst es automatisch die offizielle asdf-Installation aus
:::

## Weitere interessante Richtungen

::::ul
:::li wasm
- Beobachtet die wasm-Entwicklung aufmerksam
- x-cmd hat [wasmer](/de/pkg/wasmer.md), [wasmedge](/de/pkg/wasmedge.md), [wasmtime](/de/pkg/wasmtime.md) aufgenommen
- Die aktuelle Größe der wasm-Laufzeitumgebung ist nicht klein, und Start- und Laufzeit sind noch nicht wirklich zufriedenstellend
- Ein plattformübergreifendes einheitliches Sicherheitsmodell ist das wichtigste Highlight von wasm - darauf freuen wir uns
:::

:::li cosmo
[cosmo](/de/mod/cosmo.md) wird von der legendären Ingenieurin [Justine Tunney](https://justine.lol) entwickelt, ein beeindruckendes und sehr vollständiges Projekt, das in den letzten Jahren entstanden ist.

Kürzlich wurde ein gleichnamiges Modul ergänzt:
- Bündelt einige Funktionen, um häufige Probleme beim Einsatz des cosmo-Systems zu lösen
- Lädt automatisch herunter und bietet Lösungen für die globale und die systemweite Installation von cosmo-Anwendungen
- Liefert eine interaktive TUI-Anwendung und Befehlsvervollständigung

Aktuell bietet das Ökosystem [cosmo](/de/mod/cosmo.md) mehr als 100 gängige Werkzeuge.
:::

:::li Container- und Isolationstechnologien
Container (docker, podman, bwrap) sowie chroot/proot:
- Diese Werkzeuge und Technologien sind ausgezeichnet, lassen sich aber nur unter Linux einsetzen
- Beobachtet laufend rootless Container
- x-cmd hat die Stärke dieser Werkzeuge in Modulen demonstriert
:::
::::

## Das [x install](/de/install/.md)-Modul nutzen, um alle oben genannten Installationsmethoden zu wählen

1. Zunächst wurden alle offiziellen Installationsskripte der Form `curl | sh` gesammelt, um nicht ständig die Websites der jeweiligen Software zu suchen und daraus zu kopieren
2. Später ist geplant, die Namen aller gängigen Software, die diese Werkzeuge installieren können (nicht alle), zu vereinheitlichen und dann in das install-Modul zu integrieren
3. Nutze direkt `x install <software-name>`, um Software zu installieren
4. Während der Installation werden die zum aktuellen System passenden Installationsmethoden aufgelistet, und der Nutzer wählt die passende Methode
5. Der Aufwand ist erheblich und wird nach und nach geordnet

## Weiterführende Lektüre

- Online interaktive Ansicht aller aktuell erfassten pkg: [Interaktive pkg-Liste](/de/pkg/.md)
- [install](/de/install/.md) für den einheitlichen Softwarekatalog und die zugehörigen Daten
- [Neue pkg einreichen](/de/pkg/submit.md)

## FAQ

:::details Die Kernziele von x-cmd {open}
Viele Freunde kennen x-cmd, weil es Hunderte von Softwarewerkzeugen herunterladen kann, aber das ist nicht das Wesen und die Kernaufgabe von x-cmd.

1. Eine kleine und robuste posix-shell-Bibliothek bereitstellen, die in den meisten heutigen posix-shell-Umgebungen einsetzbar ist
2. Auf Basis von 1 einige leichte Hüllen für traditionelle Befehle entwickeln, um die Nutzererfahrung zu verbessern
3. Nutzern erlauben, ihre eigenen oder die von Teamkollegen mit einem Klick bereitzustellen und Download- sowie Abhängigkeitsprobleme automatisch zu lösen

Bei 2 und 3 sind wir auf fehlende Binärdateien gestoßen, die installiert werden mussten. Die Lösungen aus der Projektplanung vor zwei Jahren:

1. Wenn sich ein Werkzeug mit shell- und awk-Skripten lösen lässt, versuchen wir, Module zu schreiben, die es ersetzen
2. Frühzeitig haben wir statisch kompilierte Binärdateien bereitgestellt und geplant, 50 leistungsfähige und repräsentative Binärdateien sorgfältig auszuwählen; dafür wurde eigens das Modul static-build entworfen
3. Mit zunehmender Zahl und da static-build mehr Anforderungen nicht erfüllen konnte, mussten wir vor zwei Jahren versuchen, das Modul pkg zu entwickeln
:::

:::details Paketverwaltung unter Windows — scoop, winget, choco {open}
- Nur unter Windows verwendbar
- x-cmd hat die entsprechenden Module verpackt und um Vervollständigung und TUI-Oberfläche ergänzt
:::

:::details Zusammenfassung {open}
1. Ziel von x-cmd pkg ist es, offizielle Sicherheits- und Quellenprüfung zu bieten und die Installation von Binärsoftware auf transparente Weise anzubieten (github, npm)
   - x-cmd wollte ursprünglich kein Paketmanagement machen, brauchte aber selbst in minimalen Umgebungen eine möglichst wenig invasive Installation von Werkzeugen (nur abhängig von einer minimalen grundlegenden posix-Kommando-Umgebung); mit diesem Ziel wurde pkg entworfen
   - x-cmd/pkg hat nie vorgehabt, bestehende Paketverwaltungswerkzeuge Dritter zu ersetzen, schon gar nicht die des Systems
   - x-cmd pkg hat 500 Software und plant zwar weiter aufzustocken, will aber kein Allzweck-Paketmanagement-Werkzeug werden - es liefert nur Pakete, die zu den Nutzerszenarien und -anforderungen von x-cmd passen
   - Inzwischen hat pkg ein weiteres Ziel: x-cmds LLM-Modul mehr Antrieb aus Open-Source-Software zu geben
2. Die technische Essenz von x-cmd ist ein Bündel von Shell-Bibliotheken, deshalb verpackt und erweitert es bestehende Paketverwaltungswerkzeuge in der Form `x <mod>`, zum Beispiel um lokale und entfernte Paketinformationen ansehen und bedienen zu können, um mit Open-Source-Sicherheitsinformationen (osv, kve, shodan) und Werkzeugen (osv-scanner, grype) Schwachstellen vorzubeugen, schnell Proxy zu setzen und Spiegel zu wechseln:
   - System-Paketverwaltung: [apt](/de/mod/apt.md), [yum](/de/mod/yum.md), [dnf](/de/mod/dnf.md), [pacman](/de/mod/pacman.md) ...
   - Entwicklungswerkzeugverwaltung: [asdf](/de/mod/asdf.md)
   - Paketverwaltung Dritter: [brew](/de/mod/brew.md), [scoop](/de/mod/scoop.md)
   - wasm-System: [wasmer](/de/pkg/wasmer.md), [wasmedge](/de/pkg/wasmedge.md), [wasmtime](/de/pkg/wasmtime.md), usw.
   - [cosmo](/de/mod/cosmo.md)-System
3. [install](/de/install/.md):
   - Zunächst wurden alle offiziellen Installationsskripte der Form `curl | sh` gesammelt
   - Jetzt ist geplant, die Namen aller gängigen Software, die diese Werkzeuge installieren können, zu vereinheitlichen und in das install-Modul zu integrieren
:::
