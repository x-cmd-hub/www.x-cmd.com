---
url: /pl/mod/hw.md
---
# x hw

Narzędzie urządzeń peryferyjnych z trzema trybami: x hw (domyślnie = sum), x hw info, x hw ls, x hw --fresh. Wieloplatformowe (macOS/Linux) z obsługą kolorów w TTY.

## Przykłady

Przykład: Wyświetl pełny przegląd urządzeń peryferyjnych (peryferie + sieć)

```sh
x hw
```

Przykład: Wyświetl szczegółowe informacje o urządzeniach peryferyjnych

```sh
x hw info
```

Przykład: Wyświetl wszystkie urządzenia peryferyjne w zwartej tabeli

```sh
x hw ls
```

Przykład: Wymuś odświeżenie pamięci podręcznej i wyświetl przegląd

```sh
x hw --fresh
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hw sum](/pl/mod/hw/sum.md) | Domyślne podpolecenie (to samo co uruchomienie samego x hw). Wyświetla tabelę przeglądu urządzeń peryferyjnych, a następnie tabelę interfejsów sieciowych. |
| [x hw info](/pl/mod/hw/info.md) | Wyświetl szczegółowe informacje o urządzeniach peryferyjnych w formacie key:value. Sekcje: Bluetooth, Audio, Camera, Card Reader, Battery, Thunderbolt, HID. |
| [x hw ls](/pl/mod/hw/ls.md) | Wyświetl zwartą tabelę urządzeń z kolumnami: TYPE, DEVICE, DETAIL. |
