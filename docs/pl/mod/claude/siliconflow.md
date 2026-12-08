---
url: /pl/mod/claude/siliconflow.md
---
# x claude siliconflow

Uruchom claude-code i połącz się z modelem API SiliconCloud.


::: tip
Użyj `x siliconflow --cfg apikey="<your api key>"` aby skonfigurować klucz API, umożliwiając claude-code poprawny dostęp do modelu API SiliconCloud.
:::


## Przykłady

Klucz API dla siliconflow jest konfigurowany interaktywnie. Ta konfiguracja będzie używana przez moduł claude i jednocześnie zastosowana do różnych modułów aplikacji dużych modeli językowych (LLM), w tym siliconflow i codex.

```sh
x siliconflow init
```

Jednym poleceniem można bezpośrednio skonfigurować klucz API siliconflow. Ta konfiguracja zostanie użyta przez moduł claude i rozszerzona także na inne moduły aplikacji LLM, w tym siliconflow i codex.

```sh
x siliconflow --cfg apikey="<your api key>"
```

Uruchom claude-code i połącz się z modelem API SiliconCloud.

```sh
x claude sili
```

## Użycie

```sh
x claude siliconflow|sili
```