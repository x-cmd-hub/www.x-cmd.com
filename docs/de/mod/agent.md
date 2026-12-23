---
url: /de/mod/agent.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span>

x-cmd in Claude, Codex, Cursor, Kimi und andere KI-Tools integrieren.



Zwei Betriebsmodi:
1. request - Einmalige Schnellaufrufe für einfache Fragen und Antworten
2. job - Langfristige iterative Aufgabenausführung mit automatischer Planung und Ausführung bis zur Fertigstellung


::: tip
Beim ersten Mal führen Sie zuerst `x agent setup` zur Initialisierung aus und dann `x agent --cfg zero_harness=claude`, um das Standard-KI-Tool festzulegen
:::

::: tip Schnellstart:
1. `x agent request "Explain this code"` —— Einmalige Frage und Antwort
2. `x agent run "Add unit tests"` —— Automatisch iterieren bis zur Fertigstellung
3. `x agent run ./agent.md "Fix the bug"` —— Mit vordefinierter Konfiguration ausführen
:::

::: tip Harness ist die Aufrufschnittstelle des KI-Tools. Beliebte Optionen:
- claude —— Claude Code (am leistungsfähigsten, empfohlen)
- codex —— OpenAI Codex
- codex-ds —— OpenAI Codex + DeepSeek-Modell
- kimi-cli —— Kimi CLI
- gemini-cli —— Google Gemini
- opencode —— Open-Source-Multi-Modell-Tool

Vollständige Liste im Hinweis von `x agent --cfg`
:::

::: tip Job-Daten werden standardmäßig in `~/.x-cmd/data/agent/job/` gespeichert, ein Verzeichnis pro Aufgabe (mit Zeitstempel benannt)
Mit `--job-id` können Sie dieselbe Aufgabe über mehrere Befehle hinweg referenzieren, z. B.:



`x agent run --job-id mytask ./agent.md "do it"` und dann `x agent job status --job-id mytask`
:::

::: tip `tdown` ist die Kurzform von `teardown` — es baut die Agent-Konfiguration ab.
Es macht das Gegenteil von `setup`: entfernt die von `setup` installierten x-cmd-Prompts und skill0-Symlinks.
:::

::: tip claude-code erfordert 2.1.41+ für den Unterbefehl `claude auth`
Upgrade: `x env use claude-code` oder `npm install -g @anthropic-ai/claude-code`
:::


## Beispiele

Beispiel: Initialisieren und Standard-KI-Tool auswählen

```sh
x agent init
```

Beispiel: Erstmalige Einrichtung des KI-Tools

```sh
x agent setup
```

Beispiel: Claude als Standard-Tool festlegen

```sh
x agent --cfg zero_harness=claude
```

Beispiel: Einmalige KI-Frage und -Antwort

```sh
x agent request "Explain this code"
```

Beispiel: Langfristige Aufgabe erstellen und ausführen

```sh
x agent run "Add unit tests"
```

Beispiel: Standardisierte Aufgabe mit Konfiguration ausführen

```sh
x agent run ./agent.md "Fix the bug"
```

Beispiel: Interaktiven KI-Chat in einem Workspace starten

```sh
x agent chat --workspace ./myproject
```

Beispiel: Aufgabenstatus anzeigen (YAML-Format)

```sh
x agent job status --job-id mytask --yml
```

Beispiel: Claude-Code-Sitzungsprotokoll analysieren und Kosten- und Effizienzdaten pro Runde extrahieren

```sh
x agent stat parse claude --session-id <uuid>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x agent init](/de/mod/agent/init.md) | Agent-Konfiguration initialisieren, Standard-KI-Tool interaktiv auswählen und festlegen |
| [x agent setup](/de/mod/agent/setup.md) | Alle gängigen KI-Tools mit einem Klick konfigurieren, x-cmd-Prompts und Skills automatisch installieren |
| [x agent tdown](/de/mod/agent/tdown.md) | Setup-Konfiguration abbauen (teardown), x-cmd-Prompts und skill0-Symlinks entfernen |
| [x agent unify](/de/mod/agent/unify.md) | Verstreute KI-Tool-Konfigurationen zu einer einheitlichen ~/AGENTS.md zusammenführen |
| [x agent request](/de/mod/agent/request.md) | Einmalige nicht interaktive KI-Aufgabe — führt nach dem Senden des Prompts automatisch Befehle aus, bearbeitet Dateien und beendet sich |
| [x agent chat](/de/mod/agent/chat.md) | Interaktiven KI-Chat starten mit Sitzungswiederverwendung und Workspace-Bindung |
| [x agent --cfg](/de/mod/agent/--cfg.md) | Persistente Konfiguration (in Datei geschrieben, gültig über Shell-Sitzungen hinweg) |
| [x agent --cur](/de/mod/agent/--cur.md) | Temporäre Konfiguration (nur für die aktuelle Shell-Sitzung, wird nicht in Datei geschrieben) |
| [x agent run](/de/mod/agent/run.md) | [Abkürzungsalias] Äquivalent zu `x agent job run`, führt Aufgaben mit vordefinierter Agent-Konfiguration aus |
| [x agent isready](/de/mod/agent/isready.md) | Prüfen, ob die Agent-Initialisierung abgeschlossen ist |
| [x agent job](/de/mod/agent/job.md) | Langfristige iterative Aufgaben verwalten (erstellen, ausführen, überwachen, stoppen) |
| [x agent stat](/de/mod/agent/stat.md) | [Experimentell] Extrahiert Kosten- und Effizienzstatistiken pro Runde aus AI-Agent-Sitzungsprotokollen |
| [x agent classify](/de/mod/agent/classify.md) | Klassifiziert Inhalte mit einem LLM in vordefinierte Kategorien (--category definiert Kandidaten, positionsbasiertes `-` liest stdin) |
