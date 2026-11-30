---
url: /de/mod/ollama/cookbook-1.md
---

# x ollama - Laufzeit-Tool für große Sprachmodelle

Möchtest du große Sprachmodelle lokal laufen lassen? Ollama macht das einfach! `x ollama` kapselt Ollama und liefert ein bequemes lokales KI-Erlebnis.

## Schnellstart

```sh
x ollama                # Gespräch starten
x ollama chat llama2   # Mit llama2 chatten
```

## Kernfunktionen

### Modellverwaltung

```sh
x ollama list           # Heruntergeladene Modelle auflisten
x ollama pull llama2   # Modell herunterladen
x ollama rm llama2     # Modell löschen
```

### Modellausführung

```sh
x ollama run llama2    # Modell ausführen
x ollama chat          # Chat-Modus
x ollama generate      # Generate-Modus
```

### Schnelloperationen

```sh
x ollama <model> "question" # Schnellfrage
```

## Unterstützte Modelle

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
Beim ersten Gebrauch musst du die Modelle herunterladen, das dauert etwas länger. Sind sie einmal da, geht jeder weitere Einsatz sehr schnell!
:::

## Einsatzbereiche

*   Lokales KI-Erlebnis
*   Szenarien mit hohen Datenschutzanforderungen (die Daten bleiben lokal)
*   Offline-Einsatz
*   Entwicklung und Tests
