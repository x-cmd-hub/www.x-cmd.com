---
url: /de/mod/claude/cookbook-6.md
---

# Claude Code OpenRouter Multi-Modell-Gateway Tutorial - Konfigurationsleitfaden für x claude openrouter

[OpenRouter](https://openrouter.ai) ist ein einheitliches LLM-API-Gateway, das hunderte Modelle von Anbietern wie Anthropic, OpenAI, Google, Meta und DeepSeek hinter einer einzigen OpenAI-kompatiblen Schnittstelle bündelt. Dieses Tutorial führt dich Schritt für Schritt durch die komplette Integration mit `x claude openrouter`.

## 🚀 Schnellstart

Der komplette Ablauf besteht aus nur drei Schritten: Key holen → Konfiguration initialisieren → Claude Code starten.

::::ol
:::li OpenRouter API Key holen
Gehe zu [openrouter.ai/keys](https://openrouter.ai/keys), registriere dich und lege einen neuen API Key an. Wir empfehlen, einen eigenen Key für Claude Code anzulegen, damit du Nutzung und Kontingente später nach Zweck verwalten kannst.
:::

:::li OpenRouter konfigurieren
Mit einem einzigen Befehl startest du die interaktive Einrichtung:
```bash
x openrouter init
```
Das System fordert dich auf, den eben erhaltenen API Key einzufügen, und gleichzeitig kannst du ein Standard-Hauptmodell sowie ein Sub-Agent-Modell festlegen. Ist die Einrichtung abgeschlossen, schreibt x-cmd Key, Endpunkt und Standardmodelle sicher in Umgebungsvariablen, die `x claude openrouter` und andere OpenRouter-Module auslesen.

![1](/de/image/mod/claude.4_1.webp)
:::

:::li Claude Code starten
Nach der Initialisierung führe das hier in deinem Terminal aus:
```bash
x claude openrouter
```
x-cmd injiziert automatisch die folgenden Umgebungsvariablen in den Claude-Code-Prozess:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — leitet Anfragen an das OpenRouter-Gateway weiter
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — ersetzt die offizielle Authentifizierung
- `ANTHROPIC_MODEL` — das beim Start genutzte Standard-Hauptmodell
- `ANTHROPIC_SMALL_FAST_MODEL` — das schlanke Modell, das Sub-Agents verwenden

Ist Claude Code gestartet, arbeitest du genau wie bisher damit: Dateien lesen und schreiben, Codesuche, Terminalbefehle, Agent Skills und alle weiteren Fähigkeiten bleiben vom Wechsel des Backends unberührt.
:::
::::

## 🧠 Modelle innerhalb von Claude Code wechseln

Der eigentliche Wert des OpenRouter-Gateways liegt in „einem Endpunkt, vielen Modellen“. Bist du verbunden, kannst du das zugrunde liegende Modell ohne Neustart von Claude Code wechseln:

- **Vor dem Start festlegen**: Wähle bei `x openrouter init` ein Hauptmodell und ein Sub-Agent-Modell – zum Beispiel `anthropic/claude-sonnet-4.5`, `openai/gpt-5.4`, `google/gemini-2.5-pro`, `deepseek/deepseek-chat` und mehr.
- **Im laufenden Betrieb wechseln**: Nutze in einer Claude-Code-Konversation den Befehl `/model`, um das Modell für die aktuelle Sitzung zu wählen – der Wechsel greift sofort.
- **Bei Bedarf vergleichen**: Setze im selben Projekt unterschiedliche Modelle für verschiedene Teilaufgaben ein (etwa Claude für den Architekturentwurf, ein günstigeres Flash-Modell für kurze Codestücke und leichte Aufgaben).

Den vollständigen Modellkatalog findest du unter [openrouter.ai/models](https://openrouter.ai/models), mit Filtern nach Preis, Kontextlänge, Unterstützung von Tool-Aufrufen und mehr.

## ❓ Häufige Fragen (FAQ)

### 💸 F1: Was kostet die Nutzung von OpenRouter?

OpenRouter rechnet transparent nach Token ab und ist meist günstiger als ein direkter Aufruf der Hersteller-APIs. Nutzung und Kosten siehst du in Echtzeit in der OpenRouter-Konsole.

### 🛠️ F2: Werden die Originalfunktionen von Claude Code beeinträchtigt?

Nein. `x claude openrouter` tauscht nur den API-Endpunkt und die Authentifizierung der Inferenz-Engine aus. Alle nativen Fähigkeiten – Dateioperationen, Codesuche, Terminalausführung, Agent Skills und MCP – bleiben vollständig erhalten.

### 🚀 F3: Welches Modell passt am besten zu mir?

Das hängt von deinen konkreten Anforderungen ab:
- Willst du Unterstützung für den neuesten Tech-Stack → **GPT-5**
- Ist dir Codequalität und Architektur am wichtigsten → **Claude 4.5 Sonnet**
- Brauchst du starke mehrsprachige Unterstützung → **Gemini Pro**
- Setzt du lieber auf das Open-Source-Ökosystem → **Llama 3**

Wir empfehlen, verschiedene Modelle in echten Projekten auszuprobieren, um den KI-Partner zu finden, der am besten zu deinem Workflow passt.
