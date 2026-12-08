---
url: /pl/mod/cal.md
---
# x cal

Moduł cal to ulepszona wersja klasycznego polecenia kalendarza,

obsługująca rozszerzone informacje, takie jak znaki zodiaku i numery tygodni,

oraz oferująca więcej widoków kalendarza.

## Przykłady

Przykład: Wyświetl kalendarz bieżącego miesiąca

```sh
x cal
```

Przykład: Wyświetl kalendarz wybranego miesiąca

```sh
x cal 12 2024
```

Przykład: Wyświetl kalendarz na cały rok

```sh
x cal 2024
```

Przykład: Zapytaj o znak zodiaku dla daty

```sh
x cal zodiac 2025-06-22
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cal zodiac](/pl/mod/cal/zodiac.md) | Zapytaj o znak zodiaku na podstawie daty. Obsługuje formaty MM-DD lub MM/DD, np. 6-22, 06/22.

Automatycznie wypisuje nazwę znaku po chińsku (np. "Lew") lub po angielsku (np. "Leo") zależnie od ustawionego języka. |
