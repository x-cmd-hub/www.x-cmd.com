---
url: /de/mod/claude/cookbook-8.md
---

# Claude Code Session-Verwaltung - x claude session für interaktive Verlauf-Prüfung und Aufräumen

Je häufiger du Claude Code nutzt, desto mehr Session-Dateien sammeln sich lokal an. Diese historischen Einträge stecken oft voller wertloser Daten: leere Sessions, temporäre Sessions mit nur einem Testsatz und manchmal sensible Projektinformationen, die nicht aufbewahrt werden sollten. Zudem frisst dieser Ballast nicht nur Platz, sondern macht es auch ausgesprochen mühsam, mit dem Befehl `resume` frühere Arbeit wiederherzustellen – und jede Datei einzeln zu prüfen und zu löschen ist schlicht zu mühsam.

Genau dafür liefert `x claude sess` ein vollständiges Werkzeug: Es hilft dir, die Historie über eine **interaktive FZF-Oberfläche** schnell zu durchsuchen, und bietet komfortable Aufräumfunktionen, damit deine Entwicklungsumgebung sauber bleibt.

## Kernpunkt: interaktive FZF-Vorschau

`x claude sess` bindet die Terminal-App FZF ein und lässt dich Gespräche über eine interaktive Oberfläche durchstöbern. Du siehst auf einen Blick, wann die Sessions stattgefunden haben, zu welchen Projekten sie gehören und welche Inhalte sie haben.

**Das ist das beste Werkzeug, um die Frage „Was habe ich Claude letzte Woche ändern lassen?“ zu beantworten.**

![1](/de/image/mod/claude.6_1.webp)

Starte die Oberfläche mit diesem Befehl:

```bash
x claude sess
```

Hast du die passende Session gefunden, wählst du sie einfach aus und drückst Enter, um das Aktionsmenü zu öffnen. Die folgenden Operationen gelingen dir so, ohne komplizierte Befehlsparameter auswendig lernen zu müssen:

![2](/de/image/mod/claude.6_2.webp)

- Konversation fortsetzen: Stellt den Kontext direkt wieder her und lässt dich an unterbrochenen Aufgaben weiterarbeiten.
- Details ansehen: Liest den vollständigen Inhalt der Session im Vollbildmodus.
- Session löschen: Rämt diese nutzlose oder fehlerhafte Session direkt weg.

## Ordentlich bleiben: Sessions aufräumen

Wenn zu viele historische Sessions die Arbeitseffizienz bremsen, ist regelmäßiges Aufräumen Pflicht. `x claude sess rm` bietet sichere und flexible Löschfunktionen.

### 1. Sichere Vorschau (Dry Run)

Bevor du löschst, sieh dir besser erst an, was gelöscht würde – so vermeidest du, dass wichtige Einträge versehentlich mit weg sind:

```bash
# Zeigt nur die Sessions an, die gelöscht werden, führt aber nichts aus
x claude sess rm --dry-run <session_id>
```

![3](/de/image/mod/claude.6_3.webp)

### 2. Sammellöschung

Du kannst mehrere angegebene Session-IDs auf einmal löschen und so überflüssige Sessions schnell entsorgen:

```bash
x claude sess rm <session_id_1> <session_id_2> <session_id_3>
```

## Häufige Fragen (FAQ)

### F1: Kann ich den gesamten Claude-Code-Verlauf ansehen, ohne in einzelne Projektverzeichnisse zu wechseln?

Ja. Mit `x claude sess ls -a` listest du die historischen Sessions unter allen Projektpfaden dieses Rechners auf. Im interaktiven FZF-Modus werden ebenfalls in der Regel globale Indizes geladen (je nach Konfiguration), sodass du projektübergreifend nach Kontext suchen kannst.

### F2: Wie sehe ich den vollständigen Inhalt einer alten Session an, ohne sie zu löschen?

Wenn du keine interaktive Suche brauchst und einfach den Inhalt einer Session schnell ausgeben willst (etwa zum Kopieren in ein Dokument), nimm die Befehle `cat` oder `preview`:

- `x claude sess preview <session_id>`: Zeigt den Gesprächsverlauf in einem knappen, gut lesbaren Format (was der User gefragt, was der Assistant geantwortet hat) – ideal zum schnellen Durchsehen.
- `x claude sess cat <session_id>`: Gibt die Gesprächsdaten im TSV/JSON-Format aus, geeignet für die Weiterverarbeitung (etwa Token-Verbrauch zählen, Prompt-Muster analysieren).
