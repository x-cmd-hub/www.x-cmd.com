---
url: /pl/mod/ping/cookbook-1.md
---

# x ping - ożyw swoje testy ping!

Polecenie `ping` to szwajcarski scyzoryk diagnostyki sieciowej — prawie każdy, kto pracuje z komputerami, miał z niego korzystać. Ale czy zdarzało ci się, że jego od dziesiątek lat niezmienione wyjście tekstowe jest trochę monotonne i mało intuicyjne? `x ping` tchnie nowe życie w twoje testy `ping`, dając ci wyraźny obraz stanu sieci za pomocą kolorowych środków wizualnych.

Wyobraź sobie przejście z czarno-białego telewizora na kolorowy ekran ultra HD — taki skok doświadczenia daje `x ping`!

## Podstawowy atak: sprytniejsze doświadczenie z ping

Najprostsze użycie jest tak proste jak zwykłe `ping`. `x ping` inteligentnie wybierze domyślny cel (jeśli nie podano go), albo możesz jawnie wskazać hosta.

```sh
x ping bing.com
```

![ping_1](/pl/data-image/mod/ping_1.webp)

Po wykonaniu tego polecenia `x ping` wystartuje i wyświetli wyniki w ulepszonym "trybie verbose". Zobaczysz każdą odpowiedź oznaczoną kolorem, z czasem odpowiedzi, TTL, liczbą bajtów i innymi informacjami czytelnie ułożonymi — o wiele łatwiejsze do odczytania i analizy niż natywny `ping`.

## Wizualizacja danych: wyniki ping na pierwszy rzut oka

Prawdziwa siła `x ping` tkwi w jego zróżnicowanych trybach wizualizacji. Popatrzmy na dwa najpopularniejsze: mapę ciepła i wykres słupkowy.

::::ul
:::li Tryb mapy ciepła (`--heatmap`): wgląd w trendy jitteru sieci
Jeśli chcesz szybko zrozumieć stabilność swojego połączenia sieciowego w czasie, tryb mapy ciepła będzie najlepszym wyborem.

```sh
x ping --heatmap x-cmd.com
```

![ping_m](/pl/data-image/mod/ping_m.webp)

To polecenie wyświetli wyniki `ping x-cmd.com` w postaci mapy ciepła. Każdy mały kwadrat oznacza jedno `ping`, a kolory kodują czasy odpowiedzi: zwykle zielony oznacza niskie opóźnienie, a żółty, pomarańczowy i czerwony — coraz wyższe opóźnienie; przekroczenia limitu czasu i błędy są pokazywane wyraźnie (na przykład ciemnymi kolorami lub specjalnymi znacznikami).

Dzięki mapie ciepła widzisz nie tylko poszczególne punkty danych, ale też makrowe trendy jitteru sieci, okresowe problemy albo zmiany jakości sieci w określonych przedziałach czasu.
:::

:::li Tryb wykresu słupkowego (`--bar`): intuicyjnie poczuj wahania opóźnienia
Tryb wykresu słupkowego rysuje kolorowy blok dla czasu odpowiedzi każdego pinga.

```sh
x ping --bar bing.com
```

![ping_b](/pl/data-image/mod/ping_b.webp)

W tym trybie czas odpowiedzi każdego pakietu ping staje się wyrazistym blokiem koloru, zwykle ułożonym pionowo blokami znaków (takich jak `▂▃▅▆▇█`). Kolory też zmieniają się zależnie od poziomu opóźnienia. Takie podejście pozwala bardzo intuicyjnie dostrzec opóźnienie każdego pinga i szybko wychwycić nagłe skoki albo konsekwentnie wysokie opóźnienia.
:::
::::

## Bądź standardem: magia podpolecenia `vis`

Jedną z filozofii projektu `x ping` jest dobre współdziałanie z istniejącymi łańcuchami narzędzi. Jeśli przyzwyczaiłeś się do systemowego polecenia `ping` albo potrzebujesz użyć konkretnych natywnych parametrów `ping`, `x ping` nadal może ci posłużyć!

Dzięki podpoleceniu `vis` (visualize) możesz przekierować wyjście natywnego polecenia `ping` do `x ping vis`, aby poddać je wizualizacji.

```sh
ping bing.com | x ping vis --heatmap
```

To polecenie najpierw wykona systemowe `ping bing.com`, a następnie przekaże jego standardowe wyjście w czasie rzeczywistym do `x ping vis`. Po otrzymaniu tych surowych danych `x ping vis` sparsuje je i wyświetli w postaci mapy ciepła.

Możesz więc w dalszym ciągu używać swoich ulubionych parametrów natywnego `ping` (na przykład `ping -c 10 -i 0.2 bing.com`), a następnie przekierować wyniki do `x ping vis` i wybrać dowolny tryb wizualizacji (na przykład `--bar`, `--verbose` i inne).

## Dalsze odkrywanie

Poza opisanymi wyżej możliwościami podstawowymi `x ping` udostępnia też inne praktyczne opcje, takie jak:

::::ul
:::li `-c <count>`
Określa liczbę wysyłanych żądań ping.
:::

:::li `-w <seconds>`
Określa limit czasu oczekiwania na odpowiedzi (w różnych systemach natywne parametry limitu czasu ping mogą się różnić, a `x ping` postara się je dostosować).
:::

:::li `--raw`
Wyprowadza dane w formie surowej, do dalszego przetwarzania w skryptach.
:::

:::li `--csv` / `--tsv`
Wyprowadza dane w formacie CSV lub TSV, co ułatwia import do arkuszy kalkulacyjnych i innych narzędzi do analizy danych.
:::
::::

::: tip
`x ping` to nie tylko prosty wrapper polecenia `ping` — to potężny asystent diagnostyki sieciowej, który dzięki intuicyjnej wizualizacji pomaga ci szybciej i dokładniej rozumieć stan sieci.
:::

Wypróbuj `x ping` i przekonaj się, jak sprytniejsza i wydajniejsza jest diagnostyka sieciowa z wiersza poleceń!
