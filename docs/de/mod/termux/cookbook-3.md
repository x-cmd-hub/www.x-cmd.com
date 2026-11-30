---
url: /de/mod/termux/cookbook-3.md
---

# Termux API effizient nutzen

[Termux:API](https://github.com/termux/termux-api) bietet Termux eine Schnittstelle, über die die Android-Systemfunktionen erreichbar sind. Damit kannst du bestimmte Hardware-Fähigkeiten des Geräts über die Kommandozeile steuern, etwa Akku-Informationen, Vibration, SMS und Text-to-Speech (TTS). Die nativen Befehle sind allerdings etwas verstreut, was den Einstieg für Nutzer erschwert.

`x-cmd` kapselt diese Funktionen und vereint sie im Befehlssatz `m`. Verwandte Operationen lassen sich dadurch leichter aufrufen und merken, was die Bedienbarkeit deutlich verbessert – besonders für neue Nutzer.

## Anwendungsfälle

### 📊 `m info`: Informationen zur Termux-Systemumgebung abrufen

Dieser Befehl zeigt eine ganze Reihe von Details an – Android-Version, CPU-Architektur, App-Berechtigungen und Paketversionen – und gibt dir damit einen Überblick auf einen Blick. Ideal für Diagnose, Debugging und Rückmeldungen.
```bash
m info
```
![info](/de/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: Das Terminal sprechen lassen

Der Befehl ruft die Sprachausgabe des Systems auf und liest den angegebenen Inhalt vor (das Gerät muss TTS unterstützen).
```bash
m say "Hello, Termux user"
```
> Das eignet sich für Spracherinnerungen, Sprachassistenten oder auch "sprechende" Automatisierungsskripte. Solange das System synthetische Sprache kann (die meisten Android-Geräte haben die Sprachausgabe ab Werk installiert), lässt es sich zum Sprechen bringen!

### 💬 `m sms`: SMS-Steuerung aus dem Terminal

Ohne zusätzliche App kannst du SMS direkt über die Kommandozeile lesen und senden:

```bash
m sms ls                    # Letzte SMS-Nachrichten lesen
m sms send -n <phone> "Hello"   # Eine SMS senden
```

Standardmäßig werden die 100 neuesten SMS gelesen, sauber strukturiert und aufgeräumt dargestellt. Das passt zu Szenarien wie automatischen Backups, Inhaltsüberwachung und Testautomatisierung.
![sms](/de/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: Akkustand verwalten

Aktuellen Akkustand ansehen: `x-cmd` zeigt Akkuprozent, Ladezustand, Zustand des Akkus, Spannung und weitere Angaben in strukturierter Form an.

```bash
m battery
```

Das ist nützlich für Fernüberwachung, das Erkennen eines niedrigen Akkustands und für Skripte, die bei bestimmten Werten ausgelöst werden. Du könntest zum Beispiel ein Skript schreiben, das eine Benachrichtigung sendet oder automatisch einen Befehl ausführt, wenn der Akkustand unter 15% fällt.
![battery](/de/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: Webseiten und Dateien aus dem Terminal öffnen

Um lokale Dateien oder Online-Links zu öffnen:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

Für gezielte Webnavigation:
```bash
m br baidu.com
```

### 📳 `m vibrate`: Vibration des Telefons steuern

Der Befehl lässt das Telefon für eine angegebene Dauer (in Millisekunden) vibrieren, Standardwert sind 200ms.
```bash
m vibrate              # Vibriert standardmäßig 200ms
m vibrate 1000         # Vibriert für 1 Sekunde
m vibrate -f 3000      # Erzwingt Vibration für 3 Sekunden (auch im lautlosen Modus)
```

## Termux:API installieren

Optimale Installationsreihenfolge:

1. **Installiere zuerst die Termux:API-App.** (Termux empfiehlt offiziell, sie aus dem F-Droid App-Store oder über die [Releases des Termux:API-Plugins](https://github.com/termux/termux-api/releases) zu laden.)
2. **Installiere danach die eigentliche Termux-App.** (Termux empfiehlt offiziell, sie aus dem F-Droid App-Store oder über die [Releases der Termux-Haupt-App](https://github.com/termux/termux-app/releases) zu laden.)
3. Starte **Termux:API** und danach die **Termux App**, in genau dieser Reihenfolge.
4. Installiere im Termux-Terminal `termux-api` mit `termux pkg`:
```bash
pkg update
pkg install termux-api
```

**Wichtige Hinweise:**
1. **Berechtigungsverwaltung**
   Die Termux-App fragt die benötigten Berechtigungen je nach Funktionsumfang an. Erteile sie nach Bedarf.
2. **Voraussetzungen für den Hintergrundbetrieb**
   - Sowohl die **Termux:API**-App als auch die Haupt-App **Termux** müssen gleichzeitig im Hintergrund laufen.
   - **So funktioniert der Mechanismus**:
     - Die Haupt-App Termux (Client) kommuniziert über das `termux-api`-Toolkit mit Termux:API (Server).
     - Termux:API arbeitet als Server und stellt die Funktionen auf Systemebene bereit.
   - **Wichtige Voraussetzung**: Wenn du `termux-api`-Funktionen nutzt, muss die Termux:API-App aktiv bleiben.
> 📌 **Tipp**: Manche Android-Systeme schränken Hintergrunddienste ein.

## Fazit: Termux- und Android-Funktionen effizienter aufrufen

Termux bringt zwar von Haus aus Schnittstellen mit, um Android-Systemfunktionen zu nutzen, deren Verwendung ist aber etwas verstreut. Mit der `m`-Befehlskapselung von `x-cmd` kannst du Funktionen wie Sprachausgabe, SMS, Akkustand und Vibration schnell aufrufen, ohne komplizierte Befehle auswendig lernen zu müssen.

Das Werkzeug passt gut zu Entwicklern oder Terminal-Nutzern, die Termux für Automatisierungsskripte, Systemüberwachung, Datenbenachrichtigungen und ähnliche Szenarien nutzen wollen – und erhöht damit spürbar den praktischen Nutzen und die Arbeitseffizienz.
