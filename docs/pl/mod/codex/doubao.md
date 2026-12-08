---
url: /pl/mod/codex/doubao.md
---
# x codex doubao

Uruchom codex i połącz się z modelem doubao.


::: tip
Domyślnie używa modułu `x doubao` do konfiguracji modelu i klucza API Coding Plan. Uruchom `x doubao init`, aby zmienić model lub skonfigurować klucz API ponownie.
:::

::: tip
Alternatywnie użyj `export DOUBAO_API_KEY="<your api key>"`, aby skonfigurować klucz API Coding Plan i umożliwić codex prawidłowy dostęp do modelu doubao.
:::


## Przykłady

Klucz API Coding Plan dla doubao jest konfigurowany interaktywnie. Ta konfiguracja jest używana przez moduł codex i jednocześnie stosowana w różnych modułach aplikacji LLM, w tym doubao i claude.

```sh
x doubao init
```

Pojedynczym poleceniem można bezpośrednio skonfigurować klucz API Coding Plan dla doubao. Ta konfiguracja zostanie następnie użyta przez moduł codex i rozszerzona na inne moduły aplikacji LLM, w tym doubao i claude.

```sh
x doubao --cfg codingapikey="<your api key>"
```

Uruchom codex i połącz się z modelem doubao.

```sh
x codex doubao
```

## Użycie

```sh
x codex doubao
```