---
url: /pl/mod/ps/cookbook-1.md
---

# x ps - przyszłościowy podgląd procesów

W systemach Linux i macOS polecenie `ps` to stary znajomy służący do oglądania działających procesów. Ale czasem surowe wyjście `ps` jest przeładowane informacjami i mało intuicyjne, jeśli chodzi o filtrowanie i operacje. Teraz dzięki `x ps` możesz zarządzać procesami w systemie i wyciągać z nich wnioski w sposób bardziej nowoczesny i przyjazny. `x ps` nie tylko daje przejrzyste informacje o procesach, ale też umożliwia interaktywne operacje i łatwą konwersję formatu wyjścia.

## Interaktywna przeglądarka procesów: `x ps`

Masz dość przewijania długich list procesów w terminalu? Wystarczy uruchomić polecenie `x ps`, a uruchomi się dla ciebie interaktywna przeglądarka procesów!

```sh
x ps
```

![ps.1_1](/pl/image/mod/ps.1_1.webp)
<!-- *(Schemat: rzeczywisty interfejs pokazuje listę procesów i dostępne operacje)* -->

Ten interaktywny interfejs (oparty zwykle na `x csv app`) wyświetla informacje o procesach w przejrzystym formacie tabeli, takim jak PID, wykorzystanie CPU, wykorzystanie pamięci, czas startu, szczegóły polecenia i wiele więcej. Co więcej, możesz:

:::: ul
::: li **Nawigacja**
Przemieszczaj się po liście procesów za pomocą strzałek.
:::
::: li **Działanie na procesie**
Po wybraniu wiersza zwykle pojawia się menu, które pozwala:

- Zobaczyć szczegóły danego PID
- Wysłać sygnały (TERM, INT, KILL, …)
- Wykonać inne szybkie akcje

:::
::::

::: tip
To trochę jak dodanie graficznego frontendu do polecenia `ps`, tyle że wciąż działa on w terminalu — lekko i wydajnie.
:::

## Wyjście w formacie CSV: `x ps --csv`

Gdy potrzebujesz informacji o procesach do przetwarzania w skryptach, analizy danych lub importu do arkusza kalkulacyjnego, format CSV (Comma-Separated Values) jest zdecydowanie najlepszym wyborem. `x ps` udostępnia wygodną opcję `--csv`, która jednym kliknięciem zamienia informacje o procesach na uporządkowany format CSV.

```sh
x ps --csv
```

![ps.1_2](/pl/image/mod/ps.1_2.webp)
<!-- *(Schemat: wyniki ps aux zamienione na format CSV)* -->

::: tip
Tak sformatowane wyjście jest bardzo wygodne przy dalszym przetwarzaniu automatycznym.
:::

## Potoki i wyjście JSON: `ps -ef | x ps --tojson`

Siła `x ps` tkwi także w możliwości idealnego łączenia się z tradycyjnymi poleceniami `ps` i innymi narzędziami za pomocą potoków. Jeśli przyzwyczaiłeś się do wyjścia `ps -ef` albo potrzebujesz zamienić informacje o procesach na format JSON do wywołań API lub aplikacji webowych, `x ps` poradzi sobie z tym bez trudu.

```sh
ps -ef | x ps --tojson
```

![ps.1_3](/pl/image/mod/ps.1_3.webp)
<!-- *(Schemat: wyjście ps -ef zamienione na format JSON)* -->

To polecenie robi kilka rzeczy:

1.  `ps -ef`: najpierw wykonuje standardowe polecenie `ps -ef`, wypisując surowe informacje o procesach.
2.  `|`: przekazuje wyjście `ps -ef` do następnego polecenia przez potok.
3.  `x ps --tojson`: `x ps` odbiera dane z potoku i inteligentnie zamienia je na format JSON. Wewnętrznie próbuje sparsować wejście w formacie podobnym do ps, następnie zamienia je na CSV, a na końcu generuje JSON.

---

`x ps` znacząco poprawia użyteczność i funkcjonalność tradycyjnego polecenia `ps`, oferując interaktywny interfejs i elastyczną konwersję formatów. Niezależnie od tego, czy chodzi o codzienne oglądanie i zarządzanie procesami, czy o bardziej złożone potrzeby automatyzacji skryptów, `x ps` pomoże ci sprawić, że praca w wierszu poleceń stanie się wydajniejsza i przyjemniejsza. Wypróbuj je już teraz!
