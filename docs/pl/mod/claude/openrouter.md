---
url: /pl/mod/claude/openrouter.md
---
# x claude openrouter

Uruchom claude-code i uzyskuj dostęp do modeli AI przez OpenRouter


::: tip
Użyj `x openrouter --cfg apikey="<your api key>"` aby skonfigurować klucz API, umożliwiając claude-code dostęp do modeli AI przez OpenRouter
:::


## Przykłady

Interaktywnie skonfiguruj klucz API OpenRouter. Ta konfiguracja będzie używana przez moduł claude i współdzielona z innymi modułami LLM, takimi jak openrouter i codex

```sh
x openrouter init
```

Skonfiguruj api key dla OpenRouter jednym poleceniem. Ta konfiguracja będzie używana przez moduł claude i współdzielona z innymi modułami związanymi z LLM, takimi jak openrouter i codex

```sh
x openrouter --cfg apikey="<your api key>"
```

Uruchom claude-code z modelami AI dostępnymi przez OpenRouter

```sh
x claude or
```

## Użycie

```sh
x claude openrouter|or
```