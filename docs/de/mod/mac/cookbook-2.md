---
url: /de/mod/mac/cookbook-2.md
---

# Sandbox-Isolation für ClaudeCode / OpenClaw - x-cmd Sandbox-Leitfaden

Wenn du auf deinem Mac KI-Programmierassistenten wie ClaudeCode oder OpenClaw ausführst, führen sie verschiedene Befehle aus – vom Benutzer bereitgestellte Skripte, Werkzeuge von Drittanbietern und KI-generierten Code. Sandbox-Isolation ist unverzichtbar, um zu verhindern, dass **die KI fehlerhafte Befehle ausführt** (wie `rm -rf /`) und **bösartige Skripte Daten stehlen** (SSH-Schlüssel, Cloud-Zugangsdaten).

`x mac sb` kapselt das native `sandbox-exec` von macOS und liefert Regelsätze sowie eine fein abgestimmte Berechtigungskontrolle, sodass KI-Programmierassistenten Befehle nach dem **Prinzip der geringsten Rechte** ausführen.

## Schnellstart

### Zugriff auf sensible Verzeichnisse sperren

```bash
# claude den Zugriff auf SSH-Schlüssel, Library usw. verbieten
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/Library" claude
```

### Verhindern, dass die KI die Repository-Historie löscht

```bash
# claude das Schreiben nach ~/project/.git verbieten, um versehentliches Löschen der Repository-Historie zu vermeiden
x mac sb -9 -d w:~/project/.git claude
```

### Skripte mit minimalen Rechten ausführen

```bash
# Nur das Lesen im Verzeichnis ~/project erlauben
x mac sb -0 -a r:~/project -a x:/bin/bash bash ~/project/script.sh

# Netzwerkzugriff deaktivieren
x mac sb -9 --no-net curl --head https://x-cmd.com
```

## Warum eine Sandbox?

KI-Programmierassistenten stehen zwei großen Risiken gegenüber:

1. **KI-Halluzination oder Vergiftung**: Ausführung fehlerhafter Befehle wie `rm -rf /` oder Manipulation durch Prompt-Injections
2. **Bösartige Skripte**: Heimliches Hochladen von Nutzerdaten, Auslesen von SSH-Schlüsseln oder Cloud-Zugangsdaten

x mac sb setzt über den sandbox-exec-Mechanismus eine Sicherheitsgrenze und hält alle Probleme auf dem kleinstmöglichen Raum fest.

## Anwendungsfälle

### Fall 1: Zugriff auf sensible Verzeichnisse sperren

**Szenario**: Wenn ClaudeCode Aufgaben ausführt, könnte es versuchen, auf deine SSH-Schlüssel, Cloud-Zugangsdaten und andere sensible Daten zuzugreifen.

**Lösung**: Zugriff auf sensible Verzeichnisse sperren

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" -d "$HOME/.kube" claude
```

So kann ClaudeCode Projektdateien normal lesen und schreiben, aber nicht auf SSH-Schlüssel und Cloud-Zugangsdaten zugreifen.

### Fall 2: Löschen wichtiger Dateien verhindern

**Szenario**: Du bittest ClaudeCode, das Projekt aufzuräumen, und die KI bereitet versehentlich vor, das `.git`-Verzeichnis zu löschen.

**Lösung**: Löschen bestimmter Verzeichnisse sperren

```bash
x mac sb -9 -d w:~/project/.git claude
```

Jetzt schlägt selbst `rm -rf .git` fehl, wenn die KI es ausführt, und du verlierst deine Versionshistorie nicht.

## FAQ

### Q: Beeinträchtigt das vollständige Sperren des Netzwerkzugriffs den normalen Betrieb von ClaudeCode?

Ja, das tut es. ClaudeCode braucht Netzwerkverbindungen, um mit seinem Backend zu kommunizieren. Wird der Netzwerkzugriff komplett deaktiviert, kann die KI nicht mehr arbeiten.

Empfohlen ist der **Denylist-Modus**: Mit `-9` erlaubst du standardmäßig alles und sperrst dann nur sensible Verzeichnisse:

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" claude
```

### Q: Wie verhindert man, dass die KI zerstörende Schreiboperationen ausführt?

Mit `-d w:directory` sperrst du Schreibzugriffe auf bestimmte Verzeichnisse. Im Beispiel ist im Projektverzeichnis nur das Lesen erlaubt, das Schreiben ist gesperrt:

```bash
x mac sb -9 -d w:~/project claude
```

### Q: Worin unterscheiden sich die Regelsätze -9 und -0?

- `-9`: Alles standardmäßig erlauben, mit `-d` einzeln sperren (Denylist-Modus, für die meisten Fälle geeignet)
- `-0`: Alles standardmäßig verweigern, mit `-a` einzeln erlauben (Allowlist-Modus, für hohe Sicherheitsanforderungen)

### Q: Können Regelsätze und Berechtigungsoptionen kombiniert werden?

Ja. Die Regelsätze liefern die Basisberechtigungen, die Berechtigungsoptionen passen darauf an. Zum Beispiel:

```bash
x mac sb -3 -a ~ bash -c 'ls ~'
```

Der Regelsatz `-3` liefert die Basisberechtigungen, `-a ~` gewährt zusätzlich Zugriff auf das Home-Verzeichnis.

### Q: Wie sieht man die erzeugte Sandbox-Konfiguration zum Debuggen?

Mit `--dryrun` wird nur die Konfiguration ausgegeben, ohne sie auszuführen, mit `--pp` bekommst du die vollständige Richtlinie:

```bash
x mac sb --dryrun -9 -d "$HOME/.ssh" claude
```
