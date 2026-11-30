---
url: /de/mod/claude/cookbook-1.md
---

# Claude Code Schnellstartanleitung - x claude Tutorial

Dieser Leitfaden hilft dir, die wichtigsten Funktionen von x claude in wenigen Minuten zu verstehen und dich schnell mit Claude Code vertraut zu machen – und die Fähigkeiten eines intelligenten KI-Programmieragenten zu erleben.

## 1. Keine Hürde! Claude Code automatisch installieren und starten

**Du musst Claude Code nicht manuell installieren.** Wenn du den Befehl x claude ausführst, erkennt x-cmd automatisch, ob Claude Code in der aktuellen Umgebung bereits installiert ist.
Ist er noch nicht installiert, lädt x-cmd ihn automatisch herunter, installiert ihn und richtet ihn für dich ein – der gesamte Ablauf verläuft ohne manuelles Zutun. Du musst Node.js weder selbst bereitstellen noch Abhängigkeiten installieren.

## 2. Freie Modellwahl! Claude, DeepSeek, Gemini, ChatGPT, Kimi, GLM und weitere KI-Modelle anbinden

### Claude-Originalmodelle anbinden

Claude Code nutzt standardmäßig die Claude-Modelle von Anthropic (etwa Claude Sonnet 4.5, Claude Opus 4.1). Für die Nutzung dieser Modelle brauchst du ein Claude-Konto.

- Anmeldemöglichkeiten: Beim ersten Ausführen von x claude fordert das System dich zur Anmeldung auf. Du kannst wählen zwischen:
    * Claude.ai-Konto (empfohlen): Geeignet für Einzelpersonen im Abo. Melde dich einfach mit deinem Claude.ai-Konto an, eine zusätzliche Konfiguration ist nicht nötig.
    * Claude Console-Konto: Geeignet für Entwickler und Unternehmen. Anmeldung per API Key, Abrechnung nach tatsächlicher Nutzung, flexiblere Zahlungsarten und höhere Nutzungskontingente.

![1](/de/image/mod/claude.1_1.webp)

Nach abgeschlossener Anmeldung werden deine Zugangsdaten automatisch verschlüsselt und lokal gespeichert. Bei späterer Nutzung musst du dich nicht erneut anmelden, das System liest die gespeicherten Zugangsdaten automatisch aus.

### DeepSeek/Gemini und andere Modelle anbinden

Neben der Claude-Modellreihe unterstützt x claude auch andere KI-Modelle als Backend-Antrieb für Claude Code.

Beispielsweise kannst du Claude Code ganz einfach auf das DeepSeek-Modell umstellen:
```bash
x deepseek init
x claude ds
```

![2](/de/image/mod/claude.1_2.webp)

Nach der Ausführung dieser Befehle nutzt Claude Code automatisch das DeepSeek-Modell für den Dialog und die Programmierunterstützung. Ebenso kannst du je nach Bedarf Gemini, Kimi, Zhipu und andere Modelle anbinden.

Ausführlichere Anleitungen zur Modellanbindung findest du in der jeweiligen Dokumentation:
- [GLM-Modell anbinden](/de/mod/claude/cookbook-2.md)
- [DeepSeek-Modell anbinden](/de/mod/claude/cookbook-5.md)

## 3. Terminal-Trick! x-cmd im Claude-Code-Dialog aufrufen

Claude Code bringt eine integrierte Ausführung von Terminalbefehlen mit. Du kannst im Dialog direkt `x`-Befehle aufrufen, um Systemoperationen oder Skripte auszuführen. Konkret geht es so:

![3](/de/image/mod/claude.1_3.webp)

1. Verwende im Claude-Code-Dialog die Taste `!`, um in den Bash-Modus (Bash mode) zu wechseln.
2. Gib im Eingabefeld anschließend weiterhin den gewünschten `x`-Befehl ein (etwa den Befehl `x ip`). Nach dem Drücken der Eingabetaste führt Claude Code den Befehl in der Terminalumgebung aus und nimmt die Ausgabe automatisch in den Dialogkontext auf, um sie weiter auszuwerten, zu formatieren oder zu verarbeiten.

Du kannst Claude Code aber auch proaktiv die Kommandozeile aufrufen lassen, indem du x-cmd im Dialog erwähnst:

```bash
> Nutze x-cmd, um die Informationen der Netzwerkschnittstellen abzurufen und zu analysieren
```

Claude Code erzeugt anhand der Anweisung Befehle, führt sie aus und liefert strukturierte Ergebnisse zurück.

## 4. KI-Skills erweitern! Claude Agent Skills mit x-cmd verwalten

Claude Code unterstützt den Mechanismus der Agent Skills. Damit kann dein Claude Code bestimmte komplexe Aufgaben besser bewältigen – etwa technische Dokumente nach Markenrichtlinien zu verfassen, fortgeschrittene Datenanalysen durchzuführen oder Code nach bewährten Verfahren zu prüfen. Du verwaltest diese Skills über den Befehl `skill` des Moduls `x claude`. Hier ein paar gängige Anwendungsfälle:

1. Verfügbare Fach-Skills (Skills) abfragen: Mit dem Befehl `x claude skill ll` kannst du die Liste der Agent Skills abfragen, die von der **x-cmd-Plattform und der Community** geteilt werden.
2. Fach-Skills für Claude Code hinzufügen: Wenn du die benötigten Skills kennst, installierst du sie mit dem Befehl `x claude skill use` schnell aus einem Remote-Repository oder von einem lokalen Pfad.

![4](/de/image/mod/claude.1_4.webp)

> Wichtig: Nach Abschluss der Installation starte Claude Code bitte neu, damit die neuen Agent Skills erfolgreich geladen und aktiviert werden.

Mehr zum Thema `x claude skill` findest du im folgenden Artikel:
- [x claude skill - Verwaltung von KI-Agent-Fach-Skills](/de/mod/claude.md)
