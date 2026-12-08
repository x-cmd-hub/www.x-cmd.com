---
url: /pl/mod/colr/cookbook-1.md
---


# x colr: Twój asystent kolorów w terminalu

`x colr` to potężne narzędzie wiersza poleceń, które ułatwia znajdowanie i używanie kolorów w terminalu. Obsługuje kilka systemów kolorów, w tym 8-kolorowy, 256-kolorowy i RGB, oraz oferuje różne funkcje pomagające znaleźć odpowiednie kolory i pokazać je na różne sposoby.

## Szybki start

Korzystanie z `x colr` jest bardzo proste. Najbardziej podstawowe użycie to uruchomienie `x colr`, które wyświetla wszystkie kolory z palety 256-kolorowej wraz z ich kodami i przybliżonym wyglądem.

```bash
x colr
```

Chcesz zobaczyć paletę 8-kolorową? Wystarczy uruchomić:

```bash
x colr 8
```

## Znajdowanie podobnych kolorów

Siła `x colr` tkwi w możliwości znajdowania podobnych kolorów na podstawie podanych nazw lub kodów. Na przykład, aby znaleźć kolory podobne do zielonego:

```bash
x colr ls green
```

Możesz też używać kodów kolorów RGB:

```bash
x colr rgb(0, 128, 0)  # Lub użyj hex #008000
```

Albo wprowadź bezpośrednio kod koloru hex:

```bash
x colr #008000
```


## Użycie zaawansowane: efekty tęczy i własne zakresy

`x colr` obsługuje również generowanie wyjścia w kolorach tęczy i pozwala dostosować zakresy oraz kroki kolorów:

```bash
x colr rainbow --min 100 --max 200 --step 50
```

To generuje wyjście w kolorach tęczy z minimalną wartością RGB 100, maksymalną wartością RGB 200 i wielkością kroku 50. Parametry `--min`, `--max` i `--step` możesz dowolnie dostroić. Parametr `--color` pozwala wskazać, czy używać true color, czy 256 kolorów. Parametr `--norand` wyłącza generowanie losowych kolorów.


## Predefiniowane schematy kolorów

`x colr` udostępnia kilka predefiniowanych schematów kolorów, takich jak:

::::ul
::: li **`--blue`**: wyświetla przybliżone kolory niebieski, cyjan i turkusowy
:::
::: li **`--pink`**: wyświetla przybliżone kolory fioletowy, różowy i fuksynowy
:::
::: li **`--purple`**: wyświetla przybliżone kolory niebieski, fioletowy i fuksynowy
:::
::: li **`--red`**: wyświetla przybliżone kolory czerwony, bordowy i różowy
:::
::: li **`--yellow`**: wyświetla przybliżone kolory żółty i pomarańczowy
:::
::: li **`--green`**: wyświetla przybliżone kolory zielony, morski, oliwkowy i limonowy
:::
::: li **`--gray`**: wyświetla przybliżone kolory szary
:::
::: li **`--black`**: wyświetla przybliżone kolory szary i czarny
:::
::: li **`--white`**: wyświetla przybliżone kolory szary i biały
:::
::::


Na przykład, aby zobaczyć przybliżone kolory czerwonego:

```bash
x colr --red
```


## Podsumowanie

`x colr` to potężne narzędzie do kolorów, które ułatwia pracę z kolorami w terminalu. Niezależnie od tego, czy szukasz podobnych kolorów, generujesz efekty tęczy, czy korzystasz z predefiniowanych schematów, `x colr` zaspokoi Twoje potrzeby i sprawi, że terminal będzie bardziej kolorowy. Wypróbuj je — w skryptach powłoki i aplikacjach terminalowych okaże się bardzo przydatne.
