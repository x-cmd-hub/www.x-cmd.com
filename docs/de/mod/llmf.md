---
url: /de/mod/llmf.md
---
# x llmf

Auf Basis von llamafile lokale große Sprachmodelle ausführen, ohne Abhängigkeiten und ohne Konfiguration.



Hauptfunktionen:
- Lokalen API-Server starten (serve) mit OpenAI-kompatibler Schnittstelle
- Kommandozeilenmodus (cli) für schnelle Texterzeugung
- Interaktiver Chat (chat) mit Mehrrundengesprächen
- Modellverwaltung (model) mit Download/Import/Export/Abfrage
- Text-Tokenisierung (tokenize) zur Analyse der Tokenanzahl



Unterstützte Formate: GGUF, llamafile


::: tip Hinweise zur Verwendung:
1. Führen Sie beim ersten Mal 'x llmf init' für die interaktive Einrichtung aus
2. Starten Sie den API-Dienst mit 'x llmf serve --nobrowser'
3. Verwenden Sie im Terminal den Kurzbefehl '@l' zum Chatten
4. Modelle werden in ~/.x-cmd/data/llmf/model/ gespeichert
:::


## Beispiele

Beispiel: interaktive Initialisierung

```sh
x llmf init
```

Beispiel: API-Server starten

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

Beispiel: schnelle Texterzeugung über die Kommandozeile

```sh
x llmf cli -p 'Write a Python function'
```

Beispiel: lokale Modelle auflisten

```sh
x llmf model ls
```

Beispiel: ein bestimmtes Modell herunterladen

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# Einführung



llmf (LLM file) ist ein Verwaltungswerkzeug zum Herunterladen und Verwalten häufig genutzter großer Sprachmodelle mit folgenden Zielen:


- Große Sprachmodelle herunterladen und verwalten
- LLM mit llamafile ausführen (llama.cpp stellt sowohl einen Backend-Dienst als auch einen Client-Modus bereit)
- Modelle für andere lokale Sprachmodell-Runner bereitstellen, etwa catai



TODO:


- Die optimale Version von llama.cpp passend zur Hardware der lokalen Grafikkarte des Nutzers herunterladen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x llmf serve](/de/mod/llmf/serve.md) | API-Servermodus mit OpenAI-kompatibler HTTP-Schnittstelle starten |
| [x llmf cli](/de/mod/llmf/cli.md) | Kommandozeilenmodus für schnelle einmalige Texterzeugung |
| [x llmf chat](/de/mod/llmf/chat.md) | Chatmodus für Mehrrundengespräche über eine OpenAI-kompatible API |
| [x llmf model](/de/mod/llmf/model.md) | Lokale Modellverwaltung mit Download, Import, Export und Abfrage |
| [x llmf tokenize](/de/mod/llmf/tokenize.md) | Text-Tokenisierung, Tokenanzahl und Details analysieren |
| [x llmf init](/de/mod/llmf/init.md) | Interaktiver Initialisierungsassistent für Standardmodell und Einstellungen |
| [x llmf --cfg](/de/mod/llmf/--cfg.md) | Konfigurationsverwaltung für dauerhafte Einstellungen |
| [x llmf --cur](/de/mod/llmf/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung (temporäre Überschreibung) |
