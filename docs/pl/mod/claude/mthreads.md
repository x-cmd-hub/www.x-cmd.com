---
url: /pl/mod/claude/mthreads.md
---
# x claude mthreads

Uruchom claude-code i połącz się z modelem MOORE THREADS.


::: tip
Użyj `x mthreads --cfg apikey="<your api key>"` aby skonfigurować klucz API, dzięki czemu claude-code uzyska dostęp do modelu MOORE THREADS.
:::


## Przykłady

Klucz API dla MOORE THREADS jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana w różnych modułach aplikacji Large Language Model (LLM), w tym codex.

```sh
x mthreads init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API MOORE THREADS. Ta konkretna konfiguracja zostanie użyta przez moduł claude i zostanie też rozszerzona na inne moduły aplikacji LLM, w tym codex.

```sh
x mthreads --cfg codingplan_apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem MOORE THREADS.

```sh
x claude mt
```

## Użycie

```sh
x claude mthreads|mt
```