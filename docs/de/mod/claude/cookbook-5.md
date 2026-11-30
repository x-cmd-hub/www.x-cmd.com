---
url: /de/mod/claude/cookbook-5.md
---

# DeepSeek-V4-Pro im Max-Modus mit 1M Kontext aktivieren - die volle Kraft des chinesischen Flaggschiff-Modells

DeepSeek-V4-Pro ist derzeit das stärkste Coding-Modell Chinas:

- **Code-Performance auf Spitzenklasse**: Codeforces 3206 (schlägt GPT-5.4), LiveCodeBench 93.5, SWE Verified 80.6%
- **Kontextfenster mit einer Million Token**: 1M Kontextfenster, große Codebasen sind mühelos zu bewältigen
- **Max-Denkmodus**: Deutlich tiefere Denkprozesse, wenn er aktiviert ist, optimiert für komplexe Programmieraufgaben

`x claude ds` bringt den Max-Modus und 1M Kontext schon mit aus der Box - ohne manuelles Nachjustieren.

## Schnellstart

### Schritt 1: DeepSeek API Key konfigurieren

Nachdem du einen API Key von der [DeepSeek Platform](https://platform.deepseek.com/api_keys) erhalten hast, konfigurierst du ihn mit einem einzigen Befehl:

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### Schritt 2: Claude Code starten

```bash
x claude ds
```

Das war's.

## Häufige Fragen (FAQ)

### Q: Was konfiguriert `x claude ds` automatisch?

`x claude ds` erledigt im Hintergrund drei Dinge:

| Einstellung | Automatisch gesetzter Wert | Zweck |
|--------|-----------|------|
| Modell | `deepseek-v4-pro[1m]` | Aktiviert das Kontextfenster mit einer Million Token |
| Denkmodus | `max` | Aktiviert die stärkste Denkfähigkeit |
| Subagent-Modell | `deepseek-v4-flash` | Wechselt bei einfachen Aufgaben automatisch auf das leichte Modell und hält so Tempo und Kosten im Gleichgewicht |

Der Modus `max` erhöht die Denktiefe deutlich, sodass das Modell vor der Antwort gründlicher nachdenken kann. Der Zugewinn fällt besonders bei komplexen Algorithmen, Refactorings über mehrere Dateien und kniffligen Bugfixes auf.

### Q: Warum ist DeepSeek-V4-Pro + Max-Modus die beste Wahl fürs Coding?

Die API-Preise von DeepSeek-V4-Pro liegen nur bei einem Fünftel bis einem Zehntel der gängigen internationalen Modelle. Wer häufig KI-gestützt programmiert, spart bei langfristiger Nutzung über 80 % der Kosten.

### Q: Wie setze ich DeepSeek-V4-Pro als Standardmodell von Claude Code?

Führe den folgenden Befehl aus, der die DeepSeek-Konfiguration von `x claude ds` in `~/.claude/settings.json` schreibt. Danach nutzt jeder `claude`-Befehl automatisch DeepSeek:

```bash
x claude use ds
```

### Q: Muss ich den Max-Modus oder den 1M-Kontext manuell aktivieren?

Nein. `x claude ds` verwendet standardmäßig das Modell `deepseek-v4-pro[1m]` mit auf `max` gesetzter Denkintensität - Konfiguration ist nicht nötig.

### Q: Was ist der Unterschied zwischen V4-Flash und V4-Pro?

| | V4-Pro | V4-Flash |
|---|---|---|
| Positionierung | Flaggschiff, stärkste Codefähigkeit | Leichtgewichtig, extrem kosteneffizient |
| Parameter gesamt | 1.6T | 284B |
| Aktive Parameter | 49B | 13B |
| Bestes für | Komplexe Architektur, große Refactorings | Tägliche Vervollständigungen, einfache Fragen |

`x claude ds` nutzt V4-Pro als Hauptmodell und V4-Flash als Subagent-Modell und hält so Leistung und Kosten im Gleichgewicht.
