---
url: /pl/mod/codex/kimi.md
---
# x codex kimi

Uruchom codex i połącz się z modelem kimi k2.


::: tip
Domyślnie używa modułu `x moonshot` do konfiguracji modelu i klucza API. Uruchom `x moonshot init`, aby zmienić model lub skonfigurować klucz API ponownie.
:::

::: tip
Począwszy od v0.80.0+ Codex wycofa API chat/completions i obsługuje tylko API responses. Aby nadal używać modeli, które nie obsługują API responses, uruchom `x env use codex=v0.80.0`, aby wykonać downgrading.
:::


## Przykłady

Klucz API dla kimi jest konfigurowany interaktywnie. Ta konfiguracja jest używana przez moduł codex i jednocześnie stosowana w różnych modułach aplikacji LLM, w tym moonshot i claude.

```sh
x moonshot --cfg
```

Pojedynczym poleceniem można bezpośrednio skonfigurować klucz API dla Kimi. Ta konfiguracja zostanie następnie użyta przez moduł codex i rozszerzona na inne moduły aplikacji LLM, w tym moonshot i claude.

```sh
x moonshot --cfg apikey="<your api key>"
```

Uruchom codex i połącz się z modelem kimi k2.

```sh
x codex kimi
```

## Użycie

```sh
x codex kimi
```