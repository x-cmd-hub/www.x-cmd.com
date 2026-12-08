---
url: /pl/mod/date.md
---
# x date

Pobierz bieżący czas, konwertuj formaty czasu, oblicz różnice czasu


::: tip Domyślnie wypisuje bieżący czas w formacie ISO (odpowiednik x date dump)
Gdy --&lt;fmt&gt; jest pominięty, używany jest ISO; gdy &lt;timestamp&gt; jest pominięty, używany jest bieżący czas

Obsługuje znaczniki czasu w sekundach/milisekundach/dziesiętnych (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
Programiści mogą użyć timestamp_ dla wydajności
:::


## Przykłady

Przykład: wypisz bieżący czas w formacie ISO (domyślne zachowanie dump)

```sh
x date dump
```

Przykład: format tekstowy, odpowiedni dla nazw plików

```sh
x date dump --str
```

Przykład: krótki identyfikator UTC

```sh
x date dump --vlid
```

Przykład: konwertuj znacznik czasu na ISO (sekundy/milisekundy/dziesiętne)

```sh
x date dump --iso 1743038674
```

Przykład: wyjście w niestandardowym formacie w stylu strftime

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Przykład: pobierz bieżący znacznik czasu (sekundy)

```sh
x date timestamp
```

Przykład: konwertuj ciąg czasu ISO na znacznik czasu

```sh
x date timestamp '2026-03-27 12:00:00'
```

Przykład: konwertuj ciąg daty na znacznik czasu

```sh
x date iso2ts '2026-03-27'
```

Przykład: konwertuj krótki identyfikator vlid na znacznik czasu

```sh
x date vlid2ts '260327_092434'
```

Przykład: oblicz dni między dwiema datami

```sh
x date diff '2026-01-01' '2026-03-27'
```

Przykład: oblicz odległość od wskazanej daty do dziś

```sh
x date diff '2026-03-27'
```

Przykład: oblicz różnicę między dwiema epokami (sekundy)

```sh
x date minus 1743038674 1743000000
```

Przykład: pokaż różnicę czasu w czytelnej postaci

```sh
x date minus --human 1743038674 1743000000
```

Przykład: oblicz różnicę w dniach

```sh
x date minus --day 1743038674 1743000000
```

Przykład: odejmij dwa ciągi dat

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

Przykład: sparsuj ciąg czasu ISO na znacznik czasu

```sh
x date parse '2026-03-27T09:24:34+0800'
```

Przykład: sparsuj ciąg czasu z niestandardowym fmt

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x date dump](/pl/mod/date/dump.md) | Formatuje bieżący czas lub znacznik czasu; gdy --&lt;fmt&gt; jest pominięty, używany jest ISO |
| [x date timestamp](/pl/mod/date/timestamp.md) | Pobierz bieżący znacznik czasu (sekundy) lub przekonwertuj ciąg czasu na znacznik czasu (obsługuje różne formaty ISO) |
| [x date timestamp_](/pl/mod/date/timestamp_.md) | Zapisz bieżący znacznik czasu w zmiennej x_ lub przekonwertuj ciąg czasu na znacznik czasu (bez wyjścia) |
| [x date iso2ts](/pl/mod/date/iso2ts.md) | Przekonwertuj ciąg czasu w formacie ISO na znacznik czasu (sekundy) |
| [x date vlid2ts](/pl/mod/date/vlid2ts.md) | Przekonwertuj ciąg vlid (YYMMDD_hhmmss) na znacznik czasu (sekundy) |
| [x date parse](/pl/mod/date/parse.md) | Sparsuj sformatowany ciąg czasu na znacznik czasu epoch (domyślne fmt='%Y-%m-%dT%H:%M:%S%z', bez przesunięcia używana jest strefa systemowa) |
| [x date diff](/pl/mod/date/diff.md) | Oblicz dni między dwiema datami (z jednym argumentem oblicza odległość do dziś) |
| [x date minus](/pl/mod/date/minus.md) | Oblicz różnicę między dwoma czasami (wyjście w sekundach, czytelnym czasie trwania lub dniach); przyjmuje sekundy epoch lub ciągi dat; z jednym argumentem oblicza odległość do teraz |
