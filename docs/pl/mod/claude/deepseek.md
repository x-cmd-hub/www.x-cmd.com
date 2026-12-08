---
url: /pl/mod/claude/deepseek.md
---
# x claude deepseek

Uruchom claude-code i połącz się z modelem DeepSeek.


::: tip
Użyj `x deepseek --cfg apikey="<your api key>"` aby skonfigurować klucz API, dzięki czemu claude-code uzyska dostęp do modelu DeepSeek.
:::


## Przykłady

Klucz API dla deepseek jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana w różnych modułach aplikacji Large Language Model (LLM), w tym deepseek i codex.

```sh
x deepseek init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API DeepSeek. Ta konkretna konfiguracja zostanie użyta przez moduł claude i zostanie też rozszerzona na inne moduły aplikacji LLM, w tym deepseek i codex.

```sh
x deepseek --cfg apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem DeepSeek.

```sh
x claude ds
```

## Użycie

```sh
x claude deepseek|ds
```