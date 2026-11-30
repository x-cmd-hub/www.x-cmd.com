---
url: /de/mod/agent/--cfg.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cfg

Persistente Konfiguration (in Datei geschrieben, gültig über Shell-Sitzungen hinweg)


::: info Wichtige Konfigurationsoptionen:
- zero_harness: Standardmäßiges KI-Tool (intern manchmal "harness" genannt)



Claude-Familie: claude, claude-openrouter, claude-deepseek, claude-kimi, claude-moonshot, claude-zhipu, claude-siliconflow, claude-doubao, claude-mthreads, claude-minimax, claude-ali, claude-baidu, claude-tencent

Sonstige: codex, codex-ds, cursor, gemini-cli, opencode, kimi-cli, x-chat
:::


## Beispiele

Beispiel: Claude als Standard-Tool festlegen

```sh
x agent --cfg zero_harness=claude
```

Beispiel: Aktuelle Konfiguration anzeigen

```sh
x agent --cfg cat
```

Beispiel: Gesamte Konfiguration zurücksetzen

```sh
x agent --cfg clear
```

## Verwendung

```sh
x agent --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `zero_harness=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x agent --cfg clear](#x-agent-cfg-clear) | Löscht die gesamte Konfiguration und stellt die Standardwerte wieder her |
| [x agent --cfg cat](#x-agent-cfg-cat) | Zeigt die aktuell gespeicherten Konfigurationswerte an |


### x agent --cfg clear

Löscht die gesamte Konfiguration und stellt die Standardwerte wieder her


- **Verwendung**:

```sh
x agent --cfg clear
```

### x agent --cfg cat

Zeigt die aktuell gespeicherten Konfigurationswerte an


- **Verwendung**:

```sh
x agent --cfg cat
```