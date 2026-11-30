---
url: /de/mod/notify/cookbook-1.md
---

# Nicht nur Benachrichtigungen – lass KI-Agenten dich proaktiv warnen

Dein Build läuft seit Stunden, du bist in ein anderes Fenster gewechselt und hast vergessen, wieder nachzusehen. Ein KI-Agent arbeitet seit Minuten im Hintergrund, und du weißt nicht, ob er fertig ist – ein einziger `x notify`-Befehl löst das alles.

`x notify` ist ein plattformübergreifendes Desktop-Benachrichtigungswerkzeug für macOS, Linux und Windows / WSL. Es erkennt dein System automatisch und ruft das passende native Benachrichtigungs-Backend auf (osascript / notify-send / PowerShell) – so blitzt in jeder Situation eine Systemmeldung auf.

Doch der eigentliche Wert liegt woanders – **darin, dass KI-Agenten dich proaktiv benachrichtigen, sobald Aufgaben abgeschlossen sind** – das ist es, worum es bei `x notify` wirklich geht.

## Schnellstart

### Eine einfache Benachrichtigung senden

Gib einfach den Benachrichtigungstext an. Der Titel lautet standardmäßig `X-CMD Notify`:

```bash
x notify "Build fertig"
```

### Benachrichtigungstitel anpassen

Mit `--title` (oder `-t`) setzt du einen Titel, an dem du die Benachrichtigung sofort erkennst:

```bash
x notify --title "Build" "Build fertig"
```

### Eigenes Symbol verwenden

Unter Linux und Windows kannst du mit `--icon` (oder `-i`) einen Pfad zu einem Symbol angeben:

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "Aufgabe erledigt"
```

## Lass KI-Agenten Benachrichtigungen senden

Wenn ein KI-Agent eine lange Aufgabe ausführt, kannst du nicht die ganze Zeit auf das Terminal starren. Der Agent arbeitet still vor sich hin – ohne Feedback-Schleife –, es sei denn, du fragst aktiv nach. `x notify` schließt diese Lücke: Lass den Agenten bei Fertigstellung eine Systemmeldung anzeigen, die du in jedem Fenster siehst.

Jeder KI-Agent mit Shell-Ausführungsfähigkeit (OpenClaw, Claude Code, Cursor, Windsurf usw.) kann `x notify` direkt aufrufen – ganz ohne Zusatzkonfiguration.

### OpenClaw

Füge am Ende einer OpenClaw-Skill-Definition einen Benachrichtigungsaufruf ein, damit du bei abgeschlossenen Aufgaben automatisch benachrichtigt wirst:

```text
Führe nach Abschluss aller Schritte den folgenden Befehl aus, um eine Benachrichtigung zu senden:
x notify --title "OpenClaw" "Aufgabe {task_name} abgeschlossen"
```

### Claude Code

Claude Code hat Zugriff auf Shell-Werkzeuge – sag ihm einfach im Gespräch:

```text
Erstelle den Projektbericht dieser Woche und benachrichtige mich mit x notify, wenn er fertig ist
```

Claude Code führt dann am Ende der Aufgabe automatisch `x notify --title "X-CMD Notify" "Wochenbericht erstellt"` aus.

Für mehr Automatisierung kannst du Hook-Regeln in `CLAUDE.md` schreiben, damit Claude Code nach jeder langen Aufgabe standardmäßig Benachrichtigungen sendet. Du kannst die Benachrichtigungslogik auch direkt in die Definitionen unter `/skill` einbauen.

## FAQ

### Q: Warum funktioniert `--icon` unter macOS nicht?

Der Befehl `osascript display notification` von macOS unterstützt keine Parameter für ein eigenes Symbol. `--icon` wird unter macOS stillschweigend ignoriert. Das Flag wirkt nur unter Linux (notify-send) und Windows (PowerShell).

### Q: `notify-send` unter Linux nicht gefunden?

`notify-send` ist Teil des Pakets `libnotify`. Installiere es passend zu deiner Distribution:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: Wie bringe ich KI-Agenten (OpenClaw / Claude Code) dazu, Benachrichtigungen zu senden?

Schreibe `x notify`-Befehle direkt in den Prompt oder die Skill-Definition des Agenten. Hat der Agent Zugriff auf Shell-Werkzeuge, löst er die Benachrichtigung automatisch aus. Typische Varianten:

```bash
# Verkettete Variante
x claude -p "lange Aufgabe" && x notify --title "Agent" "fertig"

# Inline-Variante (im Prompt formuliert)
Führe nach Abschluss der Aufgabe x notify --title "Agent-Aufgabe" "Aufgabe abgeschlossen" aus
```

### Q: Wie gehe ich mit Sonderzeichen in Nachrichten um (Anführungszeichen, Backslashes)?

Kein Problem. `x notify` maskiert Anführungszeichen und Backslashes in `msg` und `title` automatisch, damit sie zur Benachrichtigungsschnittstelle der jeweiligen Plattform passen. Übergib einfach den Rohtext – eine manuelle Behandlung ist nicht nötig.

### Q: Funktioniert das unter Windows WSL?

Ja. `x notify` sendet unter WSL native Windows-Benachrichtigungen über PowerShell – funktioniert sofort und ohne Zusatzkonfiguration.
