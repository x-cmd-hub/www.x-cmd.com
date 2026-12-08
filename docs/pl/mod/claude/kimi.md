---
url: /pl/mod/claude/kimi.md
---
# x claude kimi

Uruchom claude-code i połącz się z modelem kimi.


::: tip
Użyj `x kimi --cfg apikey="<your api key>"` aby skonfigurować klucz API, umożliwiając claude-code poprawny dostęp do modelu kimi.
:::


## Przykłady

Klucz API dla kimi jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana do różnych modułów aplikacji dużych modeli językowych (LLM), w tym moonshot i codex.

```sh
x kimi init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API Kimi. Ta konfiguracja zostanie użyta przez moduł claude i rozszerzona także na inne moduły aplikacji LLM, w tym moonshot i codex.

```sh
x kimi --cfg apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem kimi.

```sh
x claude kimi
```

## Użycie

```sh
x claude kimi
```