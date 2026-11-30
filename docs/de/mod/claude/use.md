---
url: /de/mod/claude/use.md
---
# x claude use

Konfiguriere claude-code für die Nutzung eines angegebenen Drittanbieter-Modellanbieters


::: tip Verwenden Sie den Befehl `use`, um claude-code auf einen Modellanbieter eines Drittanbieters umzustellen (z. B. DeepSeek, Kimi usw.).
Dieser Befehl ändert ~/.claude/settings.json, um die entsprechenden Umgebungsvariablen zu setzen.

Unterstützte Anbieter: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



Die richtige Vorgehensweise wählen:
- Für die On-Demand-Nutzung verschiedener Modelle verwenden Sie Befehle wie `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter) usw. Diese Befehle holen den API-Schlüssel aus dem jeweiligen Modul und starten claude-code direkt
- Wenn der Befehl `claude` dauerhaft einen bestimmten Anbieter verwenden soll (z. B. immer Zhipu glm bei `claude`), verwenden Sie `x claude use glm`, das die Konfiguration in ~/.claude/settings.json schreibt
- Wenn Sie einen bestimmten Anbieter nur für das aktuelle Projekt verwenden möchten, verwenden Sie `x claude use --project glm`, das die Konfiguration in .claude/settings.local.json im aktuellen Projekt schreibt
:::


## Beispiele

claude-code für die Nutzung des Modells DeepSeek V4 konfigurieren (global)

```sh
x claude use ds
```

Zhipu glm-Modell für das aktuelle Projekt verwenden (nur auf Projektebene)

```sh
x claude use --project glm
```

MiniMax-Modell für das aktuelle Projekt verwenden (nur auf Projektebene)

```sh
x claude use --project mm
```

claude-code für die Nutzung des Xiaomi Token Plan konfigurieren

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

Konfiguriere claude-code für die Nutzung des lokalen ollama-Dienstes mit dem Modell gpt-oss:20b

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Verwendung

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Modellanbieters<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | URL des benutzerdefinierten API-Endpunkts |
| `#3` | API-Schlüssel |
| `#4` | Modellname |
| `#5` | Name des schnellen Modells (optional, Standard ist der Modellname) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--project`, `-p` | Konfiguration in die projektspezifische settings.local.json (.claude/settings.local.json) statt global schreiben |
