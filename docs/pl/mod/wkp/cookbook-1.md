---
url: /pl/mod/wkp/cookbook-1.md
---

# x wkp - Wyszukiwanie w Wikipedii i wyciąganie informacji

Moduł `x wkp` udostępnia zestaw wygodnych poleceń do wyszukiwania w Wikipedii i wyciągania informacji. Obsługuje różne metody wyszukiwania i formaty wyjścia, a także pozwala ustawić własne proxy i endpoint API.

## Wstępna konfiguracja

Przed pierwszym użyciem zalecamy polecenie `init`, aby wykonać interaktywną konfigurację początkową:

```bash
x wkp init
```

To polecenie poprowadzi Cię przez konfigurację proxy sieciowego (opcjonalnie) i endpoint API (opcjonalnie). Możesz też użyć polecenia `--cfg` do konfiguracji ręcznej:

```bash
# Ustaw proxy
x wkp --cfg proxy=http://your_proxy:port

# Ustaw endpoint API (opcjonalnie)
x wkp --cfg endpoint=https://your_api_endpoint
```

Podgląd bieżącej konfiguracji sesji:

```bash
x wkp --cfg cat
```

Wyczyść bieżącą konfigurację sesji i przywróć wartości domyślne:

```bash
x wkp --cfg clear
```

## Wyszukiwanie stron Wikipedii

Użyj polecenia `search`, aby wyszukiwać strony Wikipedii po tytule:

```bash
x wkp search OpenAI
```

To polecenie domyślnie wypisuje wyniki wyszukiwania w formacie tekstowym. Możesz użyć parametrów `-j` lub `-y`, aby wypisać wynik w formacie JSON lub YAML:

```bash
# Wyjście w formacie JSON
x wkp search -j OpenAI

# Wyjście w formacie YAML
x wkp search -y OpenAI

# Wyjście w formacie CSV
x wkp search --csv OpenAI

# Podgląd w interaktywnym interfejsie
x wkp search --app OpenAI
```

## Pobieranie fragmentów stron

Użyj polecenia `extract`, aby pobrać fragmenty wskazanych stron Wikipedii:

```bash
x wkp extract OpenAI
```

Możesz też użyć parametrów `-j` lub `-y`, aby zmienić format wyjścia:

```bash
# Wyjście w formacie JSON
x wkp extract -j OpenAI

# Wyjście w formacie YAML
x wkp extract -y OpenAI
```

## Pobieranie podpowiedzi wyszukiwania

Użyj polecenia `suggest`, aby otrzymać podpowiedzi wyszukiwania Wikipedii:

```bash
x wkp suggest OpenAI
```

## Korzystanie z wyszukiwarki DuckDuckGo

Użyj polecenia `ddgo`, aby połączyć DuckDuckGo z wyszukiwaniem w Wikipedii:

```bash
x wkp ddgo: OpenAI
```

To polecenie używa DuckDuckGo, aby wyszukać informacje z Wikipedii powiązane z „OpenAI”.

## Otwieranie stron Wikipedii

Użyj polecenia `open`, aby otworzyć wyszukaną stronę Wikipedii w domyślnej przeglądarce:

```bash
x wkp open OpenAI
```

## Szybkie wyszukiwanie i wyciąganie

Użyj polecenia `hop`, aby szybko wyszukać tytuły stron i wypisać fragment pierwszego wyniku:

```bash
x wkp hop OpenAI
```

## Zarządzanie wartościami domyślnymi sesji

Użyj polecenia `--cur`, aby zarządzać wartościami domyślnymi bieżącej sesji:

```bash
# Ustaw proxy
x wkp --cur set proxy=http://your_proxy:port

# Ustaw endpoint API (opcjonalnie)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp obsługuje wiele formatów wyjścia, w tym tekst, JSON, YAML, CSV oraz interaktywny interfejs
:::

## Podsumowanie

Moduł `x wkp` daje potężny zestaw narzędzi do pracy z Wikipedią. Dzięki elastycznym poleceniom i opcjom konfiguracji z łatwością wyszukujesz, wyciągasz i przeglądasz informacje z Wikipedii. Więcej informacji znajdziesz na naszej stronie głównej: [https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
