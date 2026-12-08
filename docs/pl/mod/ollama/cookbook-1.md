---
url: /pl/mod/ollama/cookbook-1.md
---

# x ollama - narzędzie do uruchamiania lokalnych dużych modeli językowych

Chcesz uruchomić duże modele językowe lokalnie? Ollama to ułatwia! `x ollama` opakowuje Ollama i zapewnia wygodne doświadczenie pracy z lokalną AI.

## Szybki start

```sh
x ollama                # Rozpocznij rozmowę
x ollama chat llama2   # Rozmawiaj z llama2
```

## Kluczowe możliwości

### Zarządzanie modelami

```sh
x ollama list           # Wypisz pobrane modele
x ollama pull llama2   # Pobierz model
x ollama rm llama2     # Usuń model
```

### Uruchamianie modeli

```sh
x ollama run llama2    # Uruchom model
x ollama chat          # Tryb czatu
x ollama generate      # Tryb generowania
```

### Szybkie operacje

```sh
x ollama <model> "question" # Szybkie pytanie i odpowiedź
```

## Obsługiwane modele

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
Przy pierwszym użyciu trzeba pobrać modele, co zajmuje więcej czasu. Po pobraniu kolejne użycie będzie bardzo szybkie!
:::

## Przypadki użycia

*   Doświadczenie pracy z lokalną AI
*   Scenariusze, w których liczy się prywatność (dane pozostają lokalnie)
*   Praca offline
*   Testowanie w trakcie rozwoju
