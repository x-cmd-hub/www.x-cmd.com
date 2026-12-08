---
url: /pl/mod/claude/moonshot.md
---
# x claude moonshot

Uruchom claude-code i połącz się z modelem Moonshot AI.


::: tip
Użyj `x moonshot --cfg apikey="<your api key>"`, aby skonfigurować klucz API i umożliwić claude-code poprawny dostęp do modelu Moonshot AI
:::


## Przykłady

api key dla Moonshot jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana w różnych modułach aplikacji Large Language Model (LLM), w tym moonshot i codex.

```sh
x moonshot init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API Moonshot. Ta konkretna konfiguracja zostanie następnie użyta przez moduł claude i dodatkowo rozszerzona na inne moduły aplikacji LLM, w tym moonshot i codex.

```sh
x moonshot --cfg apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem Moonshot AI.

```sh
x claude moonshot
```

## Użycie

```sh
x claude moonshot
```