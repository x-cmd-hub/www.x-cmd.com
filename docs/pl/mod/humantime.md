---
url: /pl/mod/humantime.md
---
# x humantime

Konwertuj między sekundami a czytelnym formatem czasu.

Obsługuje automatyczne rozpoznawanie typu wejścia (liczby całkowite na czytelny format, ciągi znaków na sekundy).

Powszechnie używane do obliczania wygaśnięcia pamięci podręcznej, wyświetlania czasu trwania itp.



Jednostki czasu: d(dni), h(godziny), m(minuty), s(sekundy)


::: tip **Tryb automatyczny**: wpisz czas bezpośrednio, typ jest rozpoznawany automatycznie
- Liczba całkowita (np. 3600) → czytelny format (1h)
- Ciąg znaków (np. 2h30m) → sekundy (9000)



**Jawne podpolecenia**: fromsec, tosec, toms, in, auto

**Funkcje wewnętrzne**: fromsec_, tosec_ (zwracają zmienną x_, bez wypisywania)



**Konwencja jednostek**:
- d(dzień) h(godzina) m(minuta) s(sekunda) — wszystko małymi literami; `m` to *zawsze* minuta (narzucone przez `x sleep 1m`)
- miesiąc NIE jest obsługiwany przez `tosec_` — miesiąc ma znaczenie kalendarzowe (28/29/30/31 dni + 29 lutego w roku przestępnym); sprowadzanie go do stałych sekund byłoby kłóstwem
- rok (`y`) również nie jest obsługiwany przez `tosec_`
- Do rozkładu kalendarzowego użyj `tovar__` (wewnętrznej); miesiąc oznaczamy dwuznakowym `mo`, **nie** `m`/`M` ze strftime — strftime to specyfikacja *formatu* (`%m` = „cyfra miesiąca danej chwili”), a nie *jednostki* (`1m` = „długość jednego miesiąca”); pożyczanie jego liter to błąd kategorii
:::


## Przykłady

Przykład: przekonwertuj 3600 sekund na czytelny format (automatyczne rozpoznanie)

```sh
x humantime 3600
```

Przykład: przekonwertuj 2h30m na sekundy (automatyczne rozpoznanie)

```sh
x humantime 2h30m
```

Przykład: jawnie użyj podpolecenia fromsec do konwersji

```sh
x humantime fromsec 86400
```

Przykład: przekonwertuj 1 dzień 12 godzin na sekundy

```sh
x humantime tosec 1d12h
```

Przykład: sprawdź, czy 240 sekund mieści się w 5 minutach (kod wyjścia 0 oznacza tak)

```sh
x humantime in 5m 240
```

Przykład: bez argumentów używany jest bieżący znacznik czasu (EPOCHSECONDS)

```sh
x humantime
```

Przykład: obsługuje sekundy ułamkowe (3661,5 s = 1h1m1,5 s)

```sh
x humantime 3661.5
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x humantime fromsec](/pl/mod/humantime/fromsec.md) | Przekonwertuj sekundy na czytelny format (np. 3600 → 1h) |
| [x humantime tosec](/pl/mod/humantime/tosec.md) | Przekonwertuj czytelny format na sekundy (domyślnie liczba całkowita, użyj --decimal dla dziesiętnej) |
| [x humantime toms](/pl/mod/humantime/toms.md) | Przekonwertuj czytelny format na milisekundy (np. 2h30m → 9000000) |
| [x humantime in](/pl/mod/humantime/in.md) | Sprawdź, czy podane sekundy mieszczą się w określonym zakresie czasu |
| [x humantime auto](/pl/mod/humantime/auto.md) | Automatycznie rozpoznaj typ wejścia i przekonwertuj (domyślne podpolecenie) |
