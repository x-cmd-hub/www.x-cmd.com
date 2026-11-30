---
url: /de/mod/claude.md
---
# x claude

claude-code ist ein terminalbasierter KI-Programmieragent, entwickelt von Anthropic.

Angetrieben von den Claude Opus- oder Sonnet-Modellen ermöglicht er semantische Codebasissuche, Patch-Generierung, Befehlsausführung und Git-Operationen über natürliche Sprache.

Er unterstützt Sub-Agent-Workflows für parallele Aufgaben und steigert die Entwicklerproduktivität direkt aus der Kommandozeile.

Projekt: https://github.com/anthropics/claude-code


::: tip x-cmd bietet mehrere Möglichkeiten, claude-code mit Drittanbieter-Modellen auszuführen:
- Bedarfsbasiert: Befehle wie `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) verwenden, um den API-Schlüssel aus dem entsprechenden Modul zu holen und claude-code direkt zu starten
- Globale Konfiguration: Mit `x claude use glm` die Konfiguration nach ~/.claude/settings.json schreiben, danach verwendet der direkte Aufruf von `claude` dieses Modell
- Projektkonfiguration: Mit `x claude use --project glm` die Konfiguration nach .claude/settings.local.json im aktuellen Projekt schreiben, was nur dieses Projekt betrifft
:::


## Beispiele

Claude Code verwenden

```sh
x claude
```

FZF-App starten, um lokale Sessions interaktiv zu durchsuchen und zu verwalten

```sh
x claude sess
```

Die automatische Co-Author-Signatur von Claude Code aus Commits entfernen

```sh
x claude attribution rm
```

Statusleiste von Claude Code mit dem Theme el einrichten (Standard)

```sh
x claude stl setup
```

Token-Verbrauch und Kosten der letzten 7 Tage anzeigen

```sh
x claude usage
```

claude-code starten und eine Verbindung zum Modell DeepSeek V4 herstellen.

```sh
x claude ds
```

claude-code für die Nutzung des MiniMax Coding Plan konfigurieren

```sh
x claude use minimax
```

claude-code für die Nutzung des Xiaomi Token Plan konfigurieren

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

## Verwendung

```sh
x claude [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yolo` | Alle Operationen automatisch genehmigen (Alias für --dangerously-skip-permissions) |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claude use](/de/mod/claude/use.md) | Konfiguriere claude-code für die Nutzung eines angegebenen Drittanbieter-Modellanbieters |
| [x claude unuse](/de/mod/claude/unuse.md) | Konfiguration des Modellanbieters von Drittanbietern aus claude-code entfernen und zur Standard-API von Anthropic zurückkehren |
| [x claude openrouter](/de/mod/claude/openrouter.md) | claude-code starten und über OpenRouter auf KI-Modelle zugreifen |
| [x claude deepseek](/de/mod/claude/deepseek.md) | claude-code starten und mit dem DeepSeek-Modell verbinden. |
| [x claude kimi](/de/mod/claude/kimi.md) | claude-code starten und mit dem Kimi-Code-Modell verbinden. |
| [x claude moonshot](/de/mod/claude/moonshot.md) | claude-code starten und mit dem Moonshot AI-Modell verbinden. |
| [x claude zhipu](/de/mod/claude/zhipu.md) | claude-code starten und mit dem zhipu-Modell verbinden. |
| [x claude siliconflow](/de/mod/claude/siliconflow.md) | claude-code starten und mit dem SiliconCloud-API-Modell verbinden. |
| [x claude doubao](/de/mod/claude/doubao.md) | claude-code starten und mit dem doubao-Modell verbinden. |
| [x claude ali](/de/mod/claude/ali.md) | claude-code starten und mit dem Aliyun Bailian-Modell verbinden. |
| [x claude baidu](/de/mod/claude/baidu.md) | claude-code starten und mit dem Baidu-Qianfan-Modell verbinden. |
| [x claude tencent](/de/mod/claude/tencent.md) | claude-code starten und mit dem Tencent Cloud-Modell verbinden. |
| [x claude mthreads](/de/mod/claude/mthreads.md) | claude-code starten und mit dem MOORE THREADS-Modell verbinden. |
| [x claude minimax](/de/mod/claude/minimax.md) | claude-code starten und mit dem MiniMax-Modell verbinden. |
| [x claude skill](/de/mod/claude/skill.md) | Claude-Skills verwalten |
| [x claude statusline](/de/mod/claude/statusline.md) | Statusleisten-Komponente für Claude Code verwalten（gleichbedeutend mit `x theme statusline`） |
| [x claude usage](/de/mod/claude/usage.md) | Token-Verbrauch und Kosten analysieren |
| [x claude session](/de/mod/claude/session.md) | Lokale Claude Code-Sitzungen verwalten |
| [x claude create](/de/mod/claude/create.md) | Initialisierung der Erstellung von Plugins, Skills, Hooks usw. für Claude Code |
| [x claude setting](/de/mod/claude/setting.md) | Konfigurationsdatei für lokale Claude Code-Einstellungen verwalten |
| [x claude attribution](/de/mod/claude/attribution.md) | Konfiguration für die Zuordnung von KI-generierten Inhalten verwalten |
