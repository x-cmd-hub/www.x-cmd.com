---
url: /pl/mod/codex/zhipu.md
---
# x codex zhipu

Uruchom codex i połącz się z modelem zhipu.


::: tip
Domyślnie używa modułu `x zhipu` do konfiguracji modelu i klucza API. Uruchom `x zhipu init`, aby zmienić model lub skonfigurować klucz API ponownie.
:::

::: tip
Począwszy od v0.80.0+ Codex wycofa API chat/completions i obsługuje tylko API responses. Aby nadal używać modeli, które nie obsługują API responses, uruchom `x env use codex=v0.80.0`, aby wykonać downgrading.
:::


## Przykłady

Klucz API dla zhipu jest konfigurowany interaktywnie. Ta konfiguracja jest używana przez moduł codex i jednocześnie stosowana w różnych modułach aplikacji LLM, w tym zhipu i claude.

```sh
x zhipu --cfg
```

Pojedynczym poleceniem można bezpośrednio skonfigurować klucz API dla zhipu. Ta konfiguracja zostanie następnie użyta przez moduł codex i rozszerzona na inne moduły aplikacji LLM, w tym zhipu i claude.

```sh
x zhipu --cfg apikey="<your api key>"
```

Uruchom codex i połącz się z modelem zhipu.

```sh
x codex zhipu
```

## Użycie

```sh
x codex zhipu|glm
```