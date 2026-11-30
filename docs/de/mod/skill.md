---
url: /de/mod/skill.md
---
# x skill

Agent-Skills verwalten, um die Aufgabenausführung von LLMs zu verbessern.



Skills sind wiederverwendbare Fähigkeiten, die die Fähigkeiten von LLMs für bestimmte Aufgaben erweitern.

Mit diesem Modul kannst du Skills für verschiedene KI-Agenten durchsuchen, hinzufügen, entfernen und verwalten.


::: tip Schnellstart:
1. Führe 'x skill lr' aus, um alle verfügbaren Skills zu sehen
2. Führe 'x skill ls' aus, um die im aktuellen Projekt aktivierten Skills zu sehen
3. Führe 'x skill suggest' aus, um KI-empfohlene Skills für dein Projekt zu erhalten
:::

::: tip Präfixe für Skill-Quellen:
- clawhub/*        — Clawhub-Plattform
- x-mod/*          — x-cmd integriertes Modul
- &lt;author&gt;/&lt;name&gt;  — awesome-Liste, automatisch zwischengespeichert (z. B. anthropics/pptx)
- GitHub-URL       — direkt aus dem Repository installieren
:::

::: tip x-mod/* steht für ein integriertes x-cmd-Modul.
Nutze 'x &lt;mod&gt; --help' für die Dokumentation.

Um es über Sitzungen hinweg zu behalten, vermerke es in AGENTS.md.
:::

::: tip Skill-Verzeichnisse der Agenten (wenn --agent angegeben ist):
claude → .claude/skills/    gemini → .gemini/skills/

codex  → .codex/skills/     andere → .agents/skills/

Ohne --agent wird in sowohl .agents/skills/ als auch .claude/skills/ installiert.

Globaler Bereich: ~/.&lt;agent&gt;/skills/

Mit --skill-dir überschreibbar.
:::


## Beispiele

Beispiel: alle verfügbaren Skills auflisten

```sh
x skill lr
```

Beispiel: im aktuellen Projekt aktivierte Skills auflisten

```sh
x skill ls
```

Beispiel: KI-empfohlene Skills automatisch anwenden

```sh
x skill suggest --auto
```

Beispiel: pptx-Skill hinzufügen

```sh
x skill add anthropics/pptx
```

Beispiel: pptx-Skill nur für den claude-code-Agenten hinzufügen

```sh
x skill add anthropics/pptx --agent claude
```

Beispiel: mehrere Skills aus einem GitHub-Repo hinzufügen

```sh
x skill add https://github.com/google-gemini/gemini-skills --skill gemini-api-dev --skill gemini-interactions-api
```

Beispiel: skill-creator-Skill aus dem aktuellen Projekt entfernen

```sh
x skill rm --skill-dir .claude/skills anthropics/skill-creator
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x skill ls-remote](/de/mod/skill/ls-remote.md) | Alle verfügbaren Skills aus dem Remote-Repository auflisten |
| [x skill ls](/de/mod/skill/ls.md) | Im aktuellen Projekt aktivierte Skills auflisten |
| [x skill info](/de/mod/skill/info.md) | Indexinformationen der angegebenen Skill anzeigen |
| [x skill cat](/de/mod/skill/cat.md) | Vollständigen Inhalt der angegebenen Skill anzeigen |
| [x skill which](/de/mod/skill/which.md) | Dateipfad der angegebenen Skill anzeigen |
| [x skill update](/de/mod/skill/update.md) | Skill-Datenindex aktualisieren |
| [x skill suggest](/de/mod/skill/suggest.md) | Passende Skills basierend auf dem Projektkontext empfehlen |
| [x skill dir](/de/mod/skill/dir.md) | Angegebene Skill-Verzeichnisse zusammenfassen und auflisten |
| [x skill add](/de/mod/skill/add.md) | Skill zum aktuellen Projekt hinzufügen (installiert standardmäßig nach .agents/skills/ und .claude/skills/) |
| [x skill rm](/de/mod/skill/rm.md) | Skill aus dem aktuellen Projekt entfernen |
