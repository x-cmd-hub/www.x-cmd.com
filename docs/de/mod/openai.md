---
url: /de/mod/openai.md
---
# x openai

Integriere die OpenAI-API, um leistungsfähige KI-Funktionen bereitzustellen, darunter ChatGPT-Unterhaltungen, Textgenerierung, Bilderstellung, Sprachumwandlung und mehr


::: tip
- OpenAI-API-Schlüssel abrufen: https://platform.openai.com/api-keys
- Schnellinitialisierung der Konfiguration: Führe `x openai init` im interaktiven Modus aus; die Konfiguration wird lokal gespeichert
- API-Schlüssel direkt hinzufügen: Führe `x openai --cfg apikey=<apikey>` aus
:::


## Beispiele

Git-Commit-Nachrichten mit OpenAI erzeugen

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

Dateiinhalte mit OpenAI ins Chinesische übersetzen

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Dateiinhalte ins Chinesische übersetzen

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Ein Hundebild erzeugen

```sh
x openai image create --prompt "a dog"
```

Text zu Sprache

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## Einführung



Das openai-Modul ist ein Kommandozeilen-Werkzeug, das vom x-cmd-Team entwickelt wurde, um mit den Modellen von OpenAI zu interagieren.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x openai init](/de/mod/openai/init.md) | Konfiguration interaktiv initialisieren |
| [x openai --cfg](/de/mod/openai/--cfg.md) | Konfigurationselemente wie API-Schlüssel, Standard-Proxy und mehr verwalten |
| [x openai --cur](/de/mod/openai/--cur.md) | Standardwerte der aktuellen Sitzung verwalten |
| [x openai chat](/de/mod/openai/chat.md) | Mit OpenAI chatten |
| [x openai audio](/de/mod/openai/audio.md) | Sprache in Text und Text in Sprache umwandeln |
| [x openai image](/de/mod/openai/image.md) | Bilder erzeugen |
| [x openai finetuning](/de/mod/openai/finetuning.md) | Verwaltung des Fine-Tunings |
| [x openai embedding](/de/mod/openai/embedding.md) | Textvektorisierung |
| [x openai model](/de/mod/openai/model.md) | Modellinformationen abrufen |
