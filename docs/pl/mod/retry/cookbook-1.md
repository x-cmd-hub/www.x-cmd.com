---
url: /pl/mod/retry/cookbook-1.md
---

# x retry - narzędzie do ponawiania poleceń

Pisząc skrypty, często spotykamy się z sytuacjami, w których polecenia zawodzą z powodu wahań sieci, niedoboru zasobów albo innych przyczyn. Jeśli takie polecenia są krytycznymi krokami, wpływa to na dalszy przebieg skryptu. Polecenie `x retry` daje prosty, a zarazem potężny sposób na ponawianie nieudanych poleceń, poprawiając odporność i niezawodność skryptów.

## Dlaczego potrzebujesz ponawiania poleceń?

::::ul
:::li Wahania sieci
Podczas łączenia się z zdalnymi serwerami lub API niestabilność sieci może powodować przerwania połączenia albo przekroczenie limitu czasu żądania
:::

:::li Kontencja o zasoby
W środowiskach o dużej współbieżności niektóre zasoby mogą być zajęte przez inne procesy, co powoduje niepowodzenie polecenia
:::

:::li Chwilowe awarie
Niektóre usługi lub komponenty mogą doświadczać krótkotrwałych awarii, przez co polecenia nie wykonują się normalnie
:::
::::

Dzięki `x retry` możemy automatycznie ponawiać te nieudane polecenia, więc skrypty nie są przerywane przez sporadyczne błędy.

::: warning
Ponieważ `x retry` jest modułem napisanym w shellu, w porównaniu z rozwiązaniami binarnymi potrafi ponawiać polecenia zapisane jako funkcje shella posix; natomiast dla funkcji zdefiniowanych przez alias albo gdy x-cmd działa jako polecenie zewnętrzne w shellowach nieposix sytuacja jest nieco bardziej złożona
:::

## Podstawowe użycie `x retry`

`x retry` udostępnia następujące popularne opcje sterujące zachowaniem ponawiania:

::::ul
:::li `-i|--interval <seconds>`
Ustawia interwał ponawiania w sekundach. Domyślnie 5 sekund
:::

:::li `-m|--max <max retry>`
Ustawia maksymalną liczbę ponowień. Domyślnie -1, czyli ponawianie bez limitu. Jeśli ustawisz 3, to razem z pierwszym uruchomieniem polecenie zostanie wykonane maksymalnie 3 razy
:::
::::

**Przykład:**

Załóżmy, że musimy ponawiać polecenie `ls /nonexistent`, aż się powiedzie:

```sh
x retry ls /nonexistent
```

`x retry` będzie domyślnie ponawiać polecenie `ls /nonexistent` co 5 sekund, aż polecenie się powiedzie (zwróci kod wyjścia 0).

```sh
x retry -i 2 -m 3 ls /nonexistent
```

Ponawia polecenie `ls /nonexistent` co 2 sekundy, wykonując je maksymalnie 3 razy.

## Uwagi

### Unikaj nieskończonych pętli

Jeśli polecenie nigdy nie może się powieść, `x retry` może wpaść w nieskończoną pętlę. Dlatego zalecamy ustawienie maksymalnej liczby ponowień, aby uniknąć tej sytuacji.

::: info
Domyślnie stosujemy nieograniczone ponawianie z trzech powodów:
1. Nie znaleźliśmy uniwersalnej maksymalnej liczby ponowień, która pasowałaby do wszystkich scenariuszy.
2. W scenariuszach interaktywnego użycia większość użytkowników najpierw uruchamia retry, obserwuje przez chwilę, a potem decyduje się wyjść przez ctrl-c; albo wychodzi na chwilę i wraca, by sprawdzić wyniki. W obu przypadkach użytkownik może nie musieć ustawiać ani przemyśliwać liczby ponowień; takie użycie ma najmniejszy koszt poznawczy; oczywiście zakładamy, że użytkownicy działają rozsądnie i nie będą w nieskończoność ponawiać niebezpiecznych poleceń.
3. Ponadto przy programowaniu skryptów, jeśli użytkownik nie oczekuje nieograniczonych ponowień, powinien jawnie zdefiniować maksymalną liczbę prób, zamiast polegać na domyślnym zachowaniu modułu, aby uniknąć problemów z kompatybilnością. Domyślnie stosujemy ponawianie bez limitu, aby użytkownicy jednoznacznie określali maksymalną liczbę prób w środowiskach wywoływania skryptów.
:::

### Idempotencja poleceń

Upewnij się, że ponawiane polecenie jest idempotentne — czyli że wielokrotne wykonanie daje ten sam wynik co jednorazowe. W przeciwnym razie mogą wystąpić nieoczekiwane skutki uboczne.

## Podsumowanie

`x retry` to proste, a zarazem potężne narzędzie do ponawiania poleceń, które pomaga poprawić odporność i niezawodność skryptów. Odpowiednio konfigurując interwał ponawiania i maksymalną liczbę prób, możesz łatwo obsłużyć różne sporadyczne błędy i zapewnić płynne działanie skryptów.
