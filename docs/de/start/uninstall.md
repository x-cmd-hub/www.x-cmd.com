---
url: /de/start/uninstall.md
---

# x-cmd deinstallieren

Da x-cmd noch in einer frühen Entwicklungsphase steckt, sind manche Funktionen möglicherweise noch nicht fertig ausgearbeitet. Wir entschuldigen uns für die entstandenen Unannehmlichkeiten. Damit du deine Systemumgebung leichter wiederherstellen kannst, steht die Deinstallation an erster Stelle.

## Deinstallationsprinzipien

x-cmd soll sauber und portabel sein, deshalb ist der Deinstallationsprozess sehr einfach. x-cmd verändert Dateien in deinem Benutzerverzeichnis nur auf zwei Arten:

1. x-cmd lädt den gesamten Code und alle Laufzeitdateien in das Verzeichnis `$HOME/.x-cmd.root`
2. Damit x-cmd beim Start von bash und zsh automatisch geladen wird, wird den Dateien `.bashrc` und `.zshrc` folgender Ladecode hinzugefügt: `[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X"`

## Deinstallationsmethoden

::::ol
:::li Manuelle Deinstallation

Auf Grundlage der obigen Prinzipien sind die Deinstallationsschritte:

1. **Ladecode entfernen:** Finde in den Dateien `.bashrc` und `.zshrc` (oder der entsprechenden Startkonfiguration der Shell) die Zeilen mit `.x-cmd` und lösche sie
2. **(Optional) x-cmd-Ordner löschen:** Wenn du Code, Daten und Pakete von x-cmd vollständig entfernen willst, lösche das Verzeichnis `$HOME/.x-cmd.root`
:::
:::li Deinstallation über den Befehl

1. **Automatisches Laden deaktivieren:** Führe den Befehl `x boot clear` aus, um den Code zum automatischen Laden von x-cmd aus der Startkonfiguration zu entfernen
2. **(Optional) x-cmd-Ordner löschen:** Lösche das Verzeichnis `$HOME/.x-cmd.root` manuell: `rm -rf ~/.x-cmd.root`
:::
::::

## Hinweise

:::warning Das Löschen von `$HOME/.x-cmd.root` kann laufende x-cmd-Instanzen beeinträchtigen
Das Löschen dieses Verzeichnisses kann laufende x-cmd-Instanzen beeinträchtigen, weil sie auf Code, Konfiguration oder temporäre Dateien in diesem Verzeichnis angewiesen sind.

Empfehlungen:
1. **Schließe vor dem Löschen alle x-cmd-bezogenen Shell-Prozesse**
2. **Entferne zuerst den Ladecode:** Wenn du `$HOME/.x-cmd.root` nicht sofort löschen willst (etwa aus Sorge um den Speicherplatz), lösche am besten nur den Ladecode. Warte, bis alle zugehörigen Shell-Prozesse geschlossen sind (etwa nach einem Neustart des Systems), bevor du das Verzeichnis löschst

Das Verzeichnis `$HOME/.x-cmd.root` enthält meist nur entpackte Code- und Konfigurationsdateien und belegt daher wenig Platz; es enthält aber auch Binärdateien und Caches, die mehr Speicherplatz beanspruchen können.
:::

## FAQ

:::details Warum bieten wir keinen Mechanismus zur Erkennung von x-cmd-Prozessen an? {open}
Jedes Verfahren, um zu erkennen, ob x-cmd in anderen Shells läuft, bringt derzeit inakzeptable Nebenwirkungen mit sich:

1. **Es erfordert einen Hintergrundprozess, der im Speicher bleibt**
2. **Es erfordert Dateizugriffe, die Dateireste hinterlassen können** — Wenn die Shell unerwartet beendet wird, wird die Aufräumfunktion möglicherweise nicht ausgeführt, und es bleiben Dateien zurück
3. **Es verlängert die Startzeit**

Eine Lösung mit Hintergrundprozess könnte nach v6.0.0 in Betracht gezogen werden; dann gibt es eine ausführliche Erklärung.
:::
