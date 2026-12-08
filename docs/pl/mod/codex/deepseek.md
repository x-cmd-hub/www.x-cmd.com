---
url: /pl/mod/codex/deepseek.md
---
# x codex deepseek

Uruchom codex i połącz się z modelem DeepSeek.


::: tip
Domyślnie używa modułu `x deepseek` do konfiguracji modelu i klucza API. Uruchom `x deepseek init`, aby zmienić model lub skonfigurować klucz API ponownie.
:::

::: tip
Począwszy od v0.80.0+ Codex wycofa API chat/completions i obsługuje tylko API responses. Aby nadal używać modeli, które nie obsługują API responses, uruchom `x env use codex=v0.80.0`, aby wykonać downgrading.
:::


## Przykłady

Klucz API dla deepseek jest konfigurowany interaktywnie. Ta konfiguracja jest używana przez moduł codex i jednocześnie stosowana w różnych modułach aplikacji LLM, w tym deepseek i claude.

```sh
x deepseek init
```

Pojedynczym poleceniem można bezpośrednio skonfigurować klucz API dla DeepSeek. Ta konfiguracja zostanie następnie użyta przez moduł codex i rozszerzona na inne moduły aplikacji LLM, w tym DeepSeek i claude.

```sh
x deepseek --cfg apikey="<your api key>"
```

Uruchom codex i połącz się z modelem DeepSeek.

```sh
x codex ds
```

## Użycie

```sh
x codex deepseek|ds
```