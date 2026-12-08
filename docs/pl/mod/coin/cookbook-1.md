---
url: /pl/mod/coin/cookbook-1.md
---

# x coin - Przeglądarka informacji z platformy CoinCap

Moduł `x coin` to potężne narzędzie wiersza poleceń, które daje wygodny dostęp do informacji o kryptowalutach z platformy CoinCap. Bez żmudnych operacji w przeglądarce uzyskasz potrzebne dane za pomocą prostych poleceń.

::: tip
W związku z niedostępnością zależnego Public API moduł coin jest obecnie niedostępny. Poszukujemy rozwiązań alternatywnego, więc zostawajcie na bieżąco
:::

## Szybki start

Po zainstalowaniu `x-cmd` możesz od razu używać polecenia `x coin`. Moduł udostępnia kilka sposobów przeglądania informacji z platformy CoinCap: aplikację interaktywną, format CSV oraz format JSON.

### Aplikacja interaktywna (`--app`)

Chcesz przeglądać dane bardziej intuicyjnie? Użyj parametru `--app`, aby uruchomić aplikację interaktywną:

```bash
x coin --app
```

Ta aplikacja daje przyjazny interfejs, w którym łatwo przeglądasz informacje o różnych kryptowalutach w czasie rzeczywistym.


### Format CSV (`--csv`)

Jeśli chcesz zaimportować dane do arkusza kalkulacyjnego lub innego narzędzia do analizy danych, możesz użyć parametru `--csv`, aby wyeksportować dane w formacie CSV:

```bash
x coin --csv > coin_data.csv
```

To zapisuje informacje o kryptowalutach z platformy CoinCap w pliku `coin_data.csv`.


### Format JSON (`--json`)

Jeśli wolisz dane w formacie JSON, możesz użyć parametru `--json`:

```bash
x coin --json
```

To wypisuje informacje o kryptowalutach z platformy CoinCap w formacie JSON, co ułatwia przetwarzanie programistyczne.


## Użycie zaawansowane (może być obsługiwane w przyszłości)

Przyszłe wersje mogą dodać bardziej zaawansowane funkcje, takie jak:

:::: ul
::: li **Filtrowanie i sortowanie**
Zawężanie lub uporządkowywanie wierszy według wskaźników takich jak kapitalizacja rynkowa czy cena.
:::
::: li **Pola niestandardowe**
Wybór kolumn do wyświetlenia, aby tabela pozostała zwięzła.
:::
::: li **Częstotliwość odświeżania**
Możliwość dostosowania przez wymagających użytkowników częstotliwości odświeżania notowań.
:::
::::

## Obsługa błędów i komunikaty

Moduł `x coin` stara się obsługiwać różne sytuacje błędne i udostępnia przyjazne komunikaty. Na przykład awarie połączenia sieciowego czy błędy żądań API otrzymają odpowiednie podpowiedzi.


## Więcej informacji

Odwiedź naszą stronę główną, aby dowiedzieć się więcej: [https://x-cmd.com](https://x-cmd.com)


Mam nadzieję, że to krótkie wprowadzenie pomoże Ci szybko zacząć pracę z modułem `x coin`. Jeśli masz pytania lub sugestie, śmiało się z nami kontaktuj.
