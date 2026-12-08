---
url: /pl/mod/hn/cookbook-1.md
---

# x hn - Przeglądarka Hacker News w wierszu poleceń

Moduł `x hn` daje potężny interfejs wiersza poleceń do przeglądania wiadomości i informacji w serwisie Hacker News (HN). Pozwala oglądać różne wpisy HN w interaktywnym formacie tabeli, z wygodnym otwieraniem linków i oglądaniem danych.

## Szybki start

Domyślnie `x hn` wyświetla najpopularniejsze wpisy HN:

```bash
x hn
```

Inne rodzaje wpisów możesz oglądać następującymi poleceniami:

::::ul
:::li Nowe wpisy
`x hn new`
:::

:::li Najlepsze wpisy
`x hn best`
:::

:::li Wpisy z pytaniami
`x hn ask`
:::

:::li Wpisy z prezentacjami
`x hn show`
:::

:::li Wpisy z ofertami pracy
`x hn job`
:::
::::

## Oglądanie szczegółów wpisu

Użyj podpolecenia `item`, aby zobaczyć treść wskazanego wpisu:

```bash
x hn item <item_id>
```

`<item_id>` to numer identyfikatora wpisu. Format wyjścia możesz dostosować za pomocą następujących opcji:

::::ul
:::li `--browse`
Otwiera stronę komentarzy artykułu w HN
:::

:::li `--link`
Otwiera stronę z linkiem do artykułu w HN (jeśli istnieje)
:::

:::li `--reader`
Używa czytnika jina, aby pobrać informacje ze strony z linkiem do artykułu w HN
:::

:::li `--preview`
Wyświetla w stylu podglądu
:::

:::li `--csv`
Wyświetla w stylu CSV
:::

:::li `--json`
Wyświetla w stylu JSON
:::
::::

Na przykład, aby zobaczyć stronę komentarzy wpisu o identyfikatorze 12345:

```bash
x hn item 12345 --browse
```

## Oglądanie informacji o użytkowniku

Użyj podpolecenia `user`, aby zobaczyć informacje o użytkowniku HN:

```bash
x hn user <user_id>
```

`<user_id>` to numer identyfikatora użytkownika. Podobnie możesz użyć opcji `--app` (domyślnie, czytelny format), `--csv` czy `--json`, aby dostosować format wyjścia.

## Obliczanie indeksu h użytkownika

Użyj podpolecenia `hi` lub `hidx`, aby obliczyć indeks h użytkownika:

```bash
x hn hi <user_id>
```

`<user_id>` to numer identyfikatora użytkownika.

## Zarządzanie konfiguracją

`x hn` udostępnia elastyczne funkcje zarządzania konfiguracją:

::::ul
:::li `init`
Inicjuje konfigurację w trybie interaktywnym
:::

:::li `cfg`
Zarządza elementami konfiguracji, takimi jak czas przechowywania danych, lokalizacja danych i informacje o proxy. Możesz użyć `cfg set`, aby ustawić konfigurację, a `cfg cat`, aby zobaczyć bieżącą konfigurację. `cfg clear` czyści ustawienia bieżącej sesji i przywraca wartości domyślne
:::
::::

## wyszukiwanie za pomocą DuckDuckGo

`x hn` integruje funkcję wyszukiwania DuckDuckGo, dzięki czemu wygodnie możesz szukać informacji w serwisie Hacker News:

::::ul
:::li `x hn : <keyword>`
Użyj DuckDuckGo, aby wyszukać powiązane informacje w serwisie Hacker News
:::

:::li `x hn :: <keyword>`
Użyj DuckDuckGo i AI, aby wyszukać powiązane informacje w Hacker News
:::
::::

## Pozostałe funkcje

* **Paginacja:** `x hn` obsługuje stronicowane wyświetlanie dużej liczby wpisów, co ułatwia przeglądanie.
* **Tłumaczenie:** w połączeniu z innymi narzędziami, takimi jak `@zh` (tłumaczenie na uproszczony chiński), możesz wygodnie przetłumaczyć treść wpisów HN.
* **Zakres danych:** możesz wskazać zakres wpisów do wyświetlenia, na przykład `x hn top 11,20`, aby zobaczyć od 11. do 20. najpopularniejszego wpisu.

## Przykłady

::::ul
:::li Zobacz najlepsze wpisy HN i wyświetl je w stylu podglądu
`x hn best --preview`
:::

:::li Zobacz najpopularniejsze wpisy HN od 11 do 20, wypisane w formacie JSON
`x hn top --json 11,20`
:::

:::li Wyszukaj w Hacker News informacje związane z „nodejs”
`x hn : nodejs`
:::

:::li Wyszukaj w Hacker News informacje związane z „llama3”, z pomocą AI w wynikach
`x hn :: llama3`
:::

:::li Przetłumacz treść najlepszych wpisów HN w stylu podglądu (wymaga zainstalowania odpowiednich narzędzi do tłumaczenia)
`x hn best --preview | @zh`
:::
::::

Mam nadzieję, że ta dokumentacja pomoże Ci lepiej korzystać z modułu `x hn`. Więcej informacji znajdziesz na stronie [https://x-cmd.com](https://x-cmd.com)
