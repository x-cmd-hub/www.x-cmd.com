---
url: /pl/mod/gm.md
---
# x gm

GraphicsMagick to potężne narzędzie do przetwarzania obrazów, podobne do ImageMagick.

Ten moduł służy przede wszystkim do pomocy użytkownikom w szybkiej instalacji i używaniu graphicsmagick za pomocą pixi w środowisku bez graphicsmagick.

Informacje o pixi znajdziesz na https://prefix.dev/ lub uruchom 'x pixi --help'.

## Przykłady

Przekonwertuj obraz jpg na format png

```sh
x gm convert test.jpg test.png
```

Zmień rozmiar obrazu na nową szerokość

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

Wyświetl obsługiwane formaty obrazów dla convert

```sh
x gm convert -list formats
```

Odpowiednik polecenia `gm -help`

```sh
x gm -- -help
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gm --](/pl/mod/gm/--.md) | Bezpośrednio uruchom polecenie 'gm' |
