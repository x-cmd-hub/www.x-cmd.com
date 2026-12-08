---
url: /pl/mod/codex/minimax.md
---
# x codex minimax

Uruchom codex i połącz się z modelem MiniMax.


::: tip
Domyślnie używa modułu `x minimax` do konfiguracji modelu i klucza API. Uruchom `x minimax init`, aby zmienić model lub skonfigurować klucz API ponownie.
:::

::: tip
Łączy się przez punkt końcowy Responses planu MiniMax Token Plan. Wymagana jest subskrypcja MiniMax Token Plan oraz jej klucz API.
:::


## Przykłady

Klucz API dla MiniMax jest konfigurowany interaktywnie. Ta konfiguracja jest używana przez moduł codex i jednocześnie stosowana w różnych modułach aplikacji LLM, w tym MiniMax i claude.

```sh
x minimax init
```

Pojedynczym poleceniem można bezpośrednio skonfigurować klucz API dla MiniMax. Ta konfiguracja zostanie następnie użyta przez moduł codex i rozszerzona na inne moduły aplikacji LLM, w tym MiniMax i claude.

```sh
x minimax --cfg apikey="<your api key>"
```

Uruchom codex i połącz się z modelem MiniMax.

```sh
x codex minimax
```

## Użycie

```sh
x codex minimax|mm
```