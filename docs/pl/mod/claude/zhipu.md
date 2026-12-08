---
url: /pl/mod/claude/zhipu.md
---
# x claude zhipu

Uruchom claude-code i połącz się z modelem zhipu.


::: tip
Użyj `x zhipu --cfg apikey="<your api key>"` aby skonfigurować klucz API, dzięki czemu claude-code uzyska dostęp do modelu zhipu.
:::


## Przykłady

Klucz API dla zhipu jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana w różnych modułach aplikacji Large Language Model (LLM), w tym zhipu i codex.

```sh
x zhipu init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API zhipu. Ta konkretna konfiguracja zostanie użyta przez moduł claude i zostanie też rozszerzona na inne moduły aplikacji LLM, w tym zhipu i codex.

```sh
x zhipu --cfg apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem zhipu.

```sh
x claude zhipu
```

## Użycie

```sh
x claude zhipu
```