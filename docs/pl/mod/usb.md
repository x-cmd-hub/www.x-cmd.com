---
url: /pl/mod/usb.md
---
# x usb

Narzędzie USB: trzy tryby (x usb, x usb info, x usb ls), wieloplatformowe, kolory TTY


::: tip Narzędzie USB z trzema trybami:
- "x usb" (domyślnie = sum): szczegółowe informacje o urządzeniu + zwarta tabela urządzeń
- "x usb info": szczegółowe informacje o urządzeniu USB w formacie key:value

  (nazwa, producent, numer seryjny, prędkość, ID produktu, ID producenta, wersja urządzenia, lokalizacja)
- "x usb ls": zwarta tabela urządzeń (DEVICE, VENDOR, SPEED, SERIAL)

Wieloplatformowe (macOS/Linux) z obsługą kolorów TTY.

Prędkość pokazuje czytelne etykiety: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2).
:::


## Przykłady

Przykład: wyświetl pełny przegląd USB (tabela info + ls)

```sh
x usb
```

Przykład: wyświetl tylko informacje o urządzeniu USB

```sh
x usb info
```

Przykład: wyświetl urządzenia USB w zwartej tabeli

```sh
x usb ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x usb sum](/pl/mod/usb/sum.md) | Wyświetl pełny przegląd USB (odpowiednik x usb). |
| [x usb info](/pl/mod/usb/info.md) | Wyświetl szczegółowe informacje o urządzeniu USB w formacie key:value. |
| [x usb ls](/pl/mod/usb/ls.md) | Wyświetl zwartą tabelę urządzeń USB. |
