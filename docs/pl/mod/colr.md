---
url: /pl/mod/colr.md
---
# x colr

Wyszukiwarka kolorów to narzędzie do znajdowania kolorów ANSI i odpowiadających im kodów kolorów. Obsługuje zarówno systemy 256-kolorowe, jak i RGB.

## Przykłady

Lista kodów wszystkich kolorów w palecie 256 kolorów i ich odpowiedników przybliżonych

```sh
x colr
```

Tabela kodów kolorów przedstawiająca 8 kolorów

```sh
x colr 8
```

Znajduje kolory podobne do zielonego

```sh
x colr ls green
```

Wyświetla przybliżone kolory dla czerwonego

```sh
x colr --red
```

Znajduje kolory podobne do rgb(0,128,0)

```sh
x colr 0,128,0
```

Znajduje kolory podobne do #008000

```sh
x colr #008000
```

Wyświetla kolory tęczy z minimalną wartością RGB 100, maksymalną wartością RGB 200 i interwałem gamutu kolorów 50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x colr 8](/pl/mod/colr/8.md) | Tabela kodów kolorów przedstawiająca 8 kolorów |
| [x colr 256](/pl/mod/colr/256.md) | Tabela kodów kolorów przedstawiająca 256 kolorów |
| [x colr fz](/pl/mod/colr/fz.md) | Lista kodów wszystkich kolorów w palecie 256 kolorów i ich odpowiedników przybliżonych |
| [x colr ls](/pl/mod/colr/ls.md) | Znajduje kolory podobne do wskazanego koloru 8-kolorowego lub 256-kolorowego |
| [x colr rgb](/pl/mod/colr/rgb.md) | Znajduje kolory podobne do wskazanego koloru RGB |
| [x colr rainbow](/pl/mod/colr/rainbow.md) | Treść wyjścia wyświetlana w kolorach tęczy |
