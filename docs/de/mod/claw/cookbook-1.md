---
url: /de/mod/claw/cookbook-1.md
---

# Claude Code in deine WeChat holen — lass die KI jederzeit für dich arbeiten

Im Vergleich zu openclaw hat `x claw` drei deutliche Vorteile:

- **Leichtgewichtig und effizient**: Reines Bash, kleiner Fußabdruck, keine Abhängigkeiten nötig — schnell auf Servern und in Containern einsetzbar
- **Sicher und geschützt**: Keine geöffneten Netzwerkports, keine Firewall-Konfiguration nötig — damit fällt die Sicherheitsgefahr von der Quelle weg
- **Mit offiziellen Abos kompatibel**: Claude Code, Gemini CLI, Codex und andere offizielle Abo-Pläne lassen sich sicher nutzen, ohne dass dein Konto gesperrt werden kann

## Schnellstart

### Schritt 1: Mit WeChat verbinden

```bash
x weixin login
```

![WeChat-Anmeldung](/de/image/mod/claw.1_2.webp)

Ein QR-Code erscheint — scanne ihn mit WeChat, um dich zu verbinden.

### Schritt 2: Claw starten

```bash
x claw start
```

### Schritt 3: Loslegen

Schicke Claude Code einfach eine Nachricht auf WeChat, und `x claw` empfängt, verarbeitet und beantwortet sie automatisch.

![Ausführung](/de/image/mod/claw.1_3.webp)

## FAQ

### Q: Was passiert, wenn der Dienst unerwartet unterbrochen wird?

`x claw` hat einen eingebauten Auto-Reconnect-Mechanismus — nach der Wiederherstellung des Dienstes nimmt es die verpassten Nachrichten ohne Datenverlust wieder entgegen.

### Q: Wie sehe ich die Arbeitsprotokolle der KI ein?

`x claw` speichert jede Unterhaltung und jedes Arbeitsergebnis als Markdown-Dateien im Verzeichnis `memory/` deines lokalen Arbeitsbereichs — jederzeit kannst du damit die Historie durchsehen.

### Q: Kann mir die Nutzung von Claude Code oder anderen offiziellen Abos das Konto sperren?

Nein. `x claw` ruft lokal installierte Claude Code, Gemini CLI, Codex und andere offizielle Befehle auf, um Aufgaben auszuführen — das ist normale Nutzung dieser offiziellen Werkzeuge und verstößt nicht gegen die Abonnement-Bedingungen.

### Q: Wie konfiguriere ich Claude Code für andere Modelle?

Wenn du Claude Code mit **DeepSeek V4** oder anderen Modellen betreiben willst, lies bitte den [Integrationsleitfaden](/de/mod/claude/cookbook-5.md).

### Q: Wie wechsle ich zu Codex oder Kimi CLI als Agent-Engine?

Führe den interaktiven Einrichtungsbefehl aus:

```bash
x agent init
```

Folge den Abfragen, wähle deine Ziel-Engine und der Wechsel ist erledigt.
