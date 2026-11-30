---
url: /de/start/terminal.md
---

# Unterstützte Terminals

x-cmd ist für plattformübergreifende Kommandozeilenumgebungen ausgelegt. Die Kernfunktionen arbeiten unabhängig von grafischen Komponenten oder besonderen Terminal-Fähigkeiten. Solange der Terminal-Emulator den VT100-Standard unterstützt, kannst du die wichtigsten x-cmd-Befehle ohne zusätzliche Konfiguration nutzen.

::::ul
:::li Keine Abhängigkeiten für die Grundfunktionen
Ob du das mitgelieferte Terminal.app von macOS, das Linux-tty oder die Windows-PowerShell nutzt: x-cmd führt seine Grundbefehle in all diesen Umgebungen aus.
:::

:::li Symbol- und Zeichendarstellung
Bestimmte Module oder integrierte Drittanbieter-Werkzeuge (wie `x theme`, `lsd`, `starship` usw.) verwenden Symbole, um die Nutzererfahrung zu verbessern, und benötigen dafür spezielle Schriften wie [Nerd Fonts](/de/start/font.md). Ist das Terminal nicht richtig eingerichtet, können die Symbole als Zeichenfehler oder Fragezeichen erscheinen.

Es empfiehlt sich, Schriften mit Symbol-Erweiterungen zu installieren und zu aktivieren ([Schrift-Konfiguration](/de/start/font.md)), besonders für die folgenden Werkzeuge:
- **Dateilisten-Werkzeuge**: wie [lsd](/de/pkg/lsd.md), das Symbole nutzt, um Verzeichnisse, Dateien und symbolische Links zu unterscheiden
- **Terminal-Prompt-Themes**: wie [x theme](/de/mod/theme.md), [starship](/de/mod/starship.md), [ohmyposh](/de/mod/ohmyposh.md)
:::

:::li Unterstützung der Bildanzeige
x-cmd ist mit Werkzeugen kompatibel, die Bilder direkt im Terminal anzeigen können (etwa [yazi](/de/pkg/yazi.md)). Diese Werkzeuge setzen voraus, dass das Terminal das **Sixel-Grafikprotokoll** oder ähnliche Grafik-Erweiterungen unterstützt.

Nicht alle Terminals unterstützen derzeit Sixel. Es empfiehlt sich, ein Terminal mit Bildanzeige-Fähigkeiten zu verwenden, um solche erweiterten Funktionen zu nutzen.
:::
::::

## Terminals von Drittanbietern

Hier sind einige beliebte Terminal-Emulatoren von Drittanbietern, die wir getestet haben:

| Terminal  | Plattform             | Sixel-Bildunterstützung | Anmerkungen                                   |
|-----------|----------------------|-------------------------|-----------------------------------------------|
| Alacritty | Linux, macOS, Windows| ❓ Unbekannt            | Schnell und leichtgewichtig, aber ohne Bildanzeige |
| Ghostty   | Linux, macOS, Windows| ❓ Unbekannt            | Modernes Design, noch in Entwicklung           |
| Tabby     | Linux, macOS, Windows| ✅ Unterstützt          | Plattformübergreifend und optisch ansprechend, Bildvorschau verfügbar |
| Terminus  | Linux, macOS, Windows| ❓ Unbekannt            | Auf Electron basierend, benutzerfreundliche Oberfläche |
| Kitty     | Linux, macOS         | ⚠️ Kein Sixel, unterstützt aber Bilder | Verwendet ein eigenes Bildprotokoll, nicht Sixel-kompatibel |

Die in das System integrierten Terminals (wie macOS Terminal.app oder die Voreinstellungen der Linux-Distributionen) setzen in der Regel auf Stabilität und lassen fortgeschrittene Funktionen wie die Grafikausgabe vermissen. Deshalb wählen viele Nutzer funktionsreichere Terminals von Drittanbietern.

Wir freuen uns über jede gute Terminal-Lösung, egal ob Open Source, kommerziell oder proprietär. Wenn du Empfehlungen hast, poste sie gerne in [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224).

## FAQ

:::details Was sollen Windows-Nutzer tun, wenn sie auf Anzeigekompatibilitätsprobleme stoßen? {open}

Das Windows Terminal kann in bestimmten Szenarien Anzeigekompatibilitätsprobleme zeigen (etwa wenn du Werkzeuge wie `tmux` oder `fzf` in einer `git-bash`-Umgebung nutzt). Wenn dir solche Probleme begegnen, weiche auf die auf dieser Seite empfohlenen Terminals von Drittanbietern aus, die Windows unterstützen.
:::

Bei der Auswahl eines Terminals solltest du funktionale Anforderungen und persönliche Vorlieben abwägen. x-cmd ist bestrebt, breite Kompatibilität zu bieten und sich fortlaufend an den gängigen Trends der Terminals anzupassen.
