---
url: /de/mod/codex/cookbook-2.md
---

# `x codex ds` - Kein ChatGPT-Konto nötig! Codex ohne Hürden mit dem DeepSeek-AI-Modell verbinden

Die DeepSeek-V4-Serie unterstützt inzwischen die OpenAI Responses API, damit Codex DeepSeek direkt als Backend-Modell verwenden kann. Wenn du mit dem OpenAI-Modell Zugriffs-, Latenz- oder Kostenprobleme hast, ist DeepSeek die stabilere und günstigere Option.

## DeepSeek API Key holen

::::ol
:::li Beim DeepSeek-Portal registrieren und anmelden
Besuche das [DeepSeek-Portal](https://platform.deepseek.com/api_keys), um ein Konto zu erstellen.
:::

:::li API Key erstellen
Erzeuge auf der Seite "API Keys" einen neuen Schlüssel. Es empfiehlt sich, für verschiedene Projekte eigene Schlüssel zu verwenden, das macht Verwaltung und Nutzungsnachvollzug einfacher.
:::
::::

## Codex mit DeepSeek starten

Sobald der Key konfiguriert ist, startest du Codex über den x-cmd-Shortcut.

::::ol
:::li DeepSeek in x-cmd konfigurieren
```bash
x deepseek init
# Oder manuell setzen: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Codex starten
```bash
x codex ds
```
:::
::::

Du kannst ihn auch direkt über eine Umgebungsvariable starten:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` nutzt standardmäßig das Modell `deepseek-v4-flash` und verbindet sich mit dem DeepSeek-Responses-API-Endpunkt unter `https://api.deepseek.com`. Der Agent-Workflow und die CLI-Interaktion sind nahezu identisch mit denen des nativen ChatGPT-Modells.

## Wie unterscheidet sich das vom offiziellen DeepSeek-Setup-Skript?

Die offizielle DeepSeek-Einrichtungsanleitung verlangt meist, dass du `~/.codex/config.toml` und `models.json` direkt bearbeitest und die DeepSeek-Modell- und Provider-Einträge in die globale Konfiguration schreibst. Das funktioniert, hat aber einige Nachteile:

- **Es verändert deine bestehende Konfiguration**: Wenn `~/.codex/config.toml` bereits eigene `model`, `provider`, Freigaberichtlinien, MCP, Hooks und Ähnliches enthält, kannst du diese Einstellungen durch direktes Bearbeiten zerstören.
- **Modellwechsel sind umständlich**: Um wieder zu OpenAI zurückzukehren, musst du die Konfiguration erneut bearbeiten.

`x codex ds` geht einen anderen Weg: Es nutzt das Argument `--config` von Codex, um die DeepSeek-Einstellungen als **Überschreibungen nur für den aktuellen Start** zu übergeben:

- **Keine Änderungen an der globalen Konfiguration**: Betroffen ist nur der laufende Codex-Prozess; deine ursprüngliche `config.toml` und `models.json` bleiben unangetastet.
- **OpenAI und DeepSeek können parallel bestehen**: Ein normaler Aufruf von `x codex` nutzt weiterhin deine OpenAI-Konfiguration, während `x codex ds` vorübergehend zu DeepSeek wechselt.
