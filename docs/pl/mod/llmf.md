---
url: /pl/mod/llmf.md
---
# x llmf

Uruchamiaj lokalne duże modele językowe oparte na llamafile, bez zależności i bez konfiguracji.



Główne funkcje:
- Uruchom lokalny serwer API (serve) z interfejsem zgodnym z OpenAI
- Tryb wiersza poleceń (cli) do szybkiego generowania tekstu
- Interaktywny czat (chat) z rozmową wieloturnową
- Zarządzanie modelami (model) z pobieraniem/importem/eksportem/zapytaniem
- Tokenizacja tekstu (tokenize) do analizy liczby tokenów



Obsługiwane formaty: GGUF, llamafile


::: tip Wskazówki dotyczące użycia:
1. Przy pierwszym użyciu uruchom 'x llmf init', aby skonfigurować interaktywnie
2. Użyj 'x llmf serve --nobrowser', aby uruchomić usługę API
3. Użyj skrótu '@l' w terminalu, aby rozpocząć czat
4. Modele są przechowywane w ~/.x-cmd/data/llmf/model/
:::


## Przykłady

Przykład: inicjalizacja interaktywna

```sh
x llmf init
```

Przykład: uruchomienie serwera API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

Przykład: szybkie generowanie tekstu z wiersza poleceń

```sh
x llmf cli -p 'Write a Python function'
```

Przykład: wypisanie modeli lokalnych

```sh
x llmf model ls
```

Przykład: pobranie wskazanego modelu

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# Wprowadzenie



llmf (LLM file) to narzędzie do zarządzania pobieraniem i obsługą popularnych dużych modeli językowych, realizujące następujące cele:


- Pobieranie i zarządzanie dużymi modelami językowymi
- Uruchamianie LLM za pomocą llamafile (llama.cpp zapewnia zarówno tryb usługi zaplecza, jak i tryb klienta)
- Dostarczanie modeli innym lokalnym runnerom modeli językowych, takim jak catai



DO ZROBIENIA:


- Pobieranie optymalnej wersji llama.cpp na podstawie sprzętu graficznego użytkownika

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x llmf serve](/pl/mod/llmf/serve.md) | Uruchom tryb serwera API z interfejsem HTTP zgodnym z OpenAI |
| [x llmf cli](/pl/mod/llmf/cli.md) | Tryb wiersza poleceń do szybkiego jednorazowego generowania tekstu |
| [x llmf chat](/pl/mod/llmf/chat.md) | Tryb czatu dla rozmowy wieloturnowej przez API zgodne z OpenAI |
| [x llmf model](/pl/mod/llmf/model.md) | Zarządzanie modelami lokalnymi z pobieraniem, importem, eksportem i zapytaniem |
| [x llmf tokenize](/pl/mod/llmf/tokenize.md) | Tokenizacja tekstu, analiza liczby i szczegółów tokenów |
| [x llmf init](/pl/mod/llmf/init.md) | Interaktywny kreator konfiguracji modelu domyślnego i ustawień |
| [x llmf --cfg](/pl/mod/llmf/--cfg.md) | Zarządzanie konfiguracją dla trwałych ustawień |
| [x llmf --cur](/pl/mod/llmf/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji (tymczasowe nadpisanie) |
