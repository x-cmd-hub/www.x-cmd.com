---
url: /de/mod/free/cookbook-1.md
---

# Mac läuft langsam, Speicher voll? Die verborgene Wahrheit über den macOS-Speicher — x free deckt alles auf

Du fragst dich, ob dein Mac genug Speicher hat? vm_stat ist zu roh, und der Aktivitätsmonitor ist zu einfach.

Probier x free aus — den eigens für macOS entworfenen free-Befehl von x-cmd — und verstehe komplexe Speicherzustände auf einen Blick.

## Schnellstart

```bash
x free
```

![x free](/de/image/mod/free.1_1.webp)

x free teilt die Speicherinformationen in drei Schichten, die unterschiedlichen Bedürfnissen dienen:

- **Mem- und Swap-Schicht**: Prüfe den Speicher insgesamt und bewerte schnell, ob er reicht. Wenn du dich nicht mit Fachbegriffen plagen willst, achte einfach auf `reusable`.
- **Detail-Schicht**: Sieh, wohin der Speicher geht, und verstehe die Speichernutzung nach Verwendungszweck. Das ist die entscheidende Schicht für Speicheranalyse und Performance-Optimierung.
- **vm_stat-Schicht**: Sieh die Rohdaten der niedrigen Systemprimitiven an. Außer du bist Ops-Engineer oder Geek, kannst du das im Alltag ignorieren.


## Designphilosophie

Die zentralen Designziele des Moduls `x free`:

- **Nutzbare Abstraktionen für macOS-Nutzer**: Die Rohdaten von `vm_stat` werden zu einer logisch klaren Detail/vm_stat-Doppelschicht umsortiert, die das komplexe Speichermodell von macOS verständlich macht
- **Optimierte Darstellung für Linux-Nutzer**: Die Ausgabe des klassischen `free`-Befehls wird vereinfacht, das verwirrende `buff/cache` wird durch das Konzept `reusable` ersetzt – sofort klarer

### Kerninnovation: ein Identitätsmodell als Näherung

**Das ist kein offizielles macOS-Modell, sondern ein vom x-cmd-Team entwickeltes Original-Framework zum Verstehen von Speicher.**

Angesichts der komplexen macOS-Speicherstatistik (Dutzende von Zählern wie `wired`, `active`, `inactive`, `speculative`, `purgeable`) haben wir eine **einfache Identität** abgeleitet:

```
app + purgeable + cache ≈ active + inactive + spec
```

Diese Gleichung ist der Kerngedanke von `x free`:
- **Linke Seite (Detail-Schicht)**: Verstehe den Speicher aus der Perspektive der Verwendung — Anwendungen, freigebbare Caches, Datei-Caches
- **Rechte Seite (vm_stat-Schicht)**: Verstehe den Speicher aus der Perspektive des Zustands — aktiv, inaktiv, spekulativ

Mit dieser Identität haben wir die komplexen macOS-Speicherstatistiken **auf 6 Konzepte vereinfacht** und dabei **die wichtigen Informationen erhalten**: welcher Speicher Nutzerdaten sind (app), welcher freigegeben werden kann (purgeable/cache) und welcher vom System reserviert ist (wired).

**Der Wert dieses Designs**:
- 50 % weniger Felder als `vm_stat`, aber 90 % der Erkenntnisse bleiben erhalten
- Eine Abstraktionsebene mehr als der Aktivitätsmonitor, was Nutzern hilft zu verstehen, "wohin mein Speicher gegangen ist"
- Farben und Unterstreichungen machen die Freigabemöglichkeit auf einen Blick sichtbar

## Fortgeschrittene Nutzung

### Echtzeitüberwachung (Speicheränderungen beobachten)

Um den Verlauf der Speichernutzung zu beobachten, addiere das Flag `-s` für eine fortlaufende Aktualisierung:

```bash
x free -s 2   # Alle 2 Sekunden aktualisieren
```

Mit `Ctrl + C` beendest du die Überwachung.

### CSV-Format (für Stapelverarbeitung)

Wenn du die Daten in Tabellenkalkulationen oder Skripte importieren musst:

```bash
x free --csv   # Ausgabe im CSV-Format
```

## FAQ

### Q: Wie erkenne ich schnell, welche Art von Programm den Speicher belegt?

Führe x free aus und achte auf die Differenz zwischen used und app:
- Ist app nahe bei used, belegt das Programm selbst den Speicher (schließe es, wenn nötig)
- Ist app deutlich kleiner als used, ist es Cache (in der Regel normal)
- Bleibt wired hoch, nutzt der Systemkernel zu viel Speicher (ein Neustart ist erwähnenswert)

### Q: Ist es normal, wenn reusable niedrig ist, der Rechner aber nicht langsam wird?

Ja. Ein niedriger Wert bei reusable bedeutet nicht, dass es sofort langsamer wird – es heißt nur, dass weniger "Reservememorie" vorhanden ist. macOS komprimiert Speicher aktiv (compressed), sodass das System auch dann problemlos läuft, wenn reusable gegen 0 geht, solange compressed nicht stetig in die Höhe schießt. Worauf du wirklich achten solltest, ist reusable, das niedrig bleibt, UND compressed, das stetig wächst.

### Q: Welche Ansicht soll ich mir ansehen — Detail oder vm_stat?

Schau für den Alltag auf Detail (logische Ebene) – es sagt dir direkt, wer Speicher belegt und was freigegeben werden kann. Für die Fehlersuche nimm vm_stat (physische Ebene): sie entspricht den offiziellen Daten von Apple und eignet sich gut, um Anomalien aufzuspüren.

Dieses Zwei-Ebenen-Design macht das komplexe Speichermodell von macOS klar und leicht verständlich.

### Q: Wie unterscheidet sich das vom Aktivitätsmonitor?

`x free` zeigt professionellere Klassifikationsdaten für den Speicher:
- **wired**: Vom Systemkernel zwangsweise reservierter Speicher, der nicht freigegeben werden kann
- **active**: Von Programmen aktiv genutzter Speicher
- **inactive**: Von Programmen vorübergehend nicht genutzter Speicher (kann jederzeit wieder vergeben werden)
- **compressed**: Nach der Komprimierung belegter Speicher
- **cache**: Datei-Cache, kann jederzeit freigegeben werden
