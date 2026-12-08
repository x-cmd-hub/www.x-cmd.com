---
url: /pl/mod/claude/minimax.md
---
# x claude minimax

Uruchom claude-code i połącz się z modelem MiniMax.


::: tip
Użyj `x minimax --cfg apikey="<your api key>"` aby skonfigurować klucz API, umożliwiając claude-code poprawny dostęp do modelu MiniMax.
:::


## Przykłady

Klucz API dla MiniMax jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana do różnych modułów aplikacji dużych modeli językowych (LLM), w tym codex.

```sh
x minimax init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API MiniMax. Ta konfiguracja zostanie użyta przez moduł claude i rozszerzona także na inne moduły aplikacji LLM, w tym codex.

```sh
x minimax --cfg codingplan_apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem MiniMax.

```sh
x claude mm
```

## Użycie

```sh
x claude minimax|mm
```