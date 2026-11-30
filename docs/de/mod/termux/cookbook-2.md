---
url: /de/mod/termux/cookbook-2.md
---

# Mit Termux eine portable Linux-Entwicklungsumgebung aufbauen
## Termux + PRoot: Ein Linux-Subsystem auf dem Handy betreiben
Mit Termux und dem Werkzeug `proot-distro` kannst du unter Android mehrere gängige Linux-Distributionen (etwa Ubuntu, Debian, Alpine) betreiben. Damit steht dir eine weitgehend vollständige Linux-Umgebung zur Verfügung, ganz ohne Root-Rechte. Dank der PRoot-Technik, die `chroot` simuliert, laufen diese Distributionen im Userspace und bieten ein gewisses Maß an Isolation und Portabilität.

Um die Bedienung zu vereinfachen, kapselt `x-cmd` die Installation, den Start und die Verwaltungsprozesse. So kannst du Linux-Subsysteme mit einfacheren Befehlen schnell bereitstellen.

---
## Was ist proot-distro?

`proot-distro` ist das empfohlene Werkzeug zur Verwaltung von Linux-Subsystemen unter Termux. Es nutzt vor allem die **PRoot**-Technik, um eine Linux-Container-Umgebung im Userspace zu erzeugen, und eignet sich damit für Geräte ohne Root-Zugang.

### Merkmale:
- **Unterstützung mehrerer Distributionen**: Ubuntu, Debian, Fedora, Alpine und weitere.
- **Dateisystem-Isolation**: Jede Distribution hat ihr eigenes unabhängiges Wurzelverzeichnis.
- **Betrieb im Userspace**: Das Android-System selbst bleibt unberührt, an den Systempartitionen muss nichts geändert werden.
- **Einfache Verwaltung**: Alle Distributionsdaten liegen im Benutzerverzeichnis von Termux, lassen sich also flexibel umziehen und aufräumen.

### x-cmd verbessert die Bedienung von proot-distro
`x-cmd` liefert gekapselte Befehle wie `m pd` (für die Verwaltung von Distributionen) und `m prun` (für das Ausführen einer Distribution), damit du leichter mit Linux-Subsystemen arbeitest.

- Ein-Klick-Installation oder -Entfernung von Distributionen.
- Automatische Einrichtung regionaler Spiegelquellen (soweit verfügbar).
- Vereinfachte Befehlsstruktur und ein einheitliches Kommandoerlebnis.

> In Termux stellt `x-cmd` den Befehl `m` standardmäßig als Alias für `x termux` bereit, damit du schnell loslegen kannst. Alle folgenden Befehlsbeispiele nutzen `m` als Präfix.

**Beispiel: Ubuntu installieren und starten**
```bash
curl https://get.x-cmd.com | sh
m ubu  # Installiert und startet das Ubuntu-Subsystem
```
**Andere Linux-Umgebungen starten**
```bash
m alp   # Startet Alpine
m fed   # Startet Fedora
```

## Die wichtigsten Befehle: die `m pd`-Reihe

`m pd` ist die Kurzform von `x termux pd` und der zentrale Einstiegspunkt für proot-distro. Damit lassen sich Distributionen ansehen, installieren und entfernen:
1. Liste der unterstützten Linux-Distributionen ansehen.
```bash
m pd ls
```
2. Das Debian-Subsystem installieren.
```bash
m pd install debian
```
3. Das Ubuntu-Subsystem entfernen (also das geladene rootfs und die Umgebungskonfiguration aufräumen).
```bash
m pd remove ubuntu
```
> Du kannst dir das wie einen "Paketmanager" vorstellen, der nicht einzelne Pakete, sondern ganze Distributionen verwaltet.

---
## Spiegelbeschleunigung für proot-distro in der China-Region

Da manche proot-distro-Spiegel auf ausländischen Plattformen wie GitHub liegen, kann der Zugriff aus China langsam sein. x-cmd unternimmt dazu Folgendes:
```bash
# Mit dem Unterbefehl `cnpatch` die Download-Geschwindigkeit in der China-Region erhöhen
m pd cnpatch
```
1. **Spiegelbetrieb**: x-cmd betreibt einen Spiegel von `proot-distro` auf Codeberg.
2. **Optimierte Downloads**: Da proot-distro keinen eingebauten Mechanismus zum Wechseln der Quellen mitbringt, kopiert und ändert x-cmd das proot-distro-Skript zur Laufzeit. So werden Downloads von **Codeberg** bezogen und gleichzeitig `aria2` genutzt, damit Downloads wiederaufnehmbar sind und die Qualität erhalten bleibt.

---
## Dateizugriff: Wie teilst du Daten?
`proot-distro` bindet standardmäßig die folgenden Verzeichnisse ein:
* `~/storage`: Von Termux freigegebener externer Android-Speicher (etwa Downloads, Pictures, DCIM)
* `~`: Dein Termux-Heimatverzeichnis

So kannst du die Dateien deines Handys direkt aus der Distribution heraus bearbeiten. Zum Beispiel:
```bash
cd /data/data/com.termux/files/home/storage/downloads
ls
```
So bearbeitest du auf dem Handy heruntergeladene Dateien direkt in Ubuntu oder verarbeitest Fotos mit `python`, Videos mit `ffmpeg` oder Logdaten mit `awk`.

## Zusammenfassung: Eine praktische Werkzeugkette, um Termux zu erweitern
Wenn du Termux mit den gekapselten Befehlen von x-cmd kombinierst, kannst du unter Android schnell mehrere Linux-Subsysteme bereitstellen und starten. Das Setup eignet sich für mobile Entwicklung, Fernwartung, Lernen und Tests. Der ganze Ablauf kommt ohne Root-Rechte aus und die Konfiguration ist schlank, was es ideal für alle macht, die eine funktionierende Terminal-Umgebung brauchen.
