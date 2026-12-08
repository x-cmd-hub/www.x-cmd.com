---
url: /pl/mod/wttr.md
---
# x wttr

wttr to moduł prognozy pogody, który za pośrednictwem wttr.in pobiera aktualne informacje o pogodzie i prognozę na 3 dni dla dowolnego miejsca. Obsługuje miasta, lotniska (kody IATA), współrzędne GPS i numery kierunkowe. Możesz także wyświetlać fazy Księżyca i dostosować jednostki temperatury oraz prędkości wiatru.

## Przykłady

Przykład: Pokaż pogodę dla bieżącej lokalizacji

```sh
x wttr
```

Przykład: Pokaż pogodę dla miasta Zhongshan

```sh
x wttr zhongshan
```

Przykład: Pokaż pogodę dla Pekinu

```sh
x wttr Beijing
```

Przykład: Pokaż bieżącą fazę Księżyca

```sh
x wttr moon
```

Przykład: Pokaż fazę Księżyca dla wybranej daty

```sh
x wttr moon@2024-01-01
```

Przykład: Zobacz pogodę w aplikacji interaktywnej

```sh
x wttr --app
```

Przykład: Pokaż dzisiejszą pogodę (zwięzły format)

```sh
x wttr --api "?1n"
```

Przykład: Pokaż pogodę w jednostkach metrycznych

```sh
x wttr --unit m
```

Przykład: Pokaż pogodę w jednostkach amerykańskich

```sh
x wttr --unit u
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x wttr :help](/pl/mod/wttr/:help.md) | Zobacz oficjalną dokumentację pomocy wttr.in |
| [x wttr --app](/pl/mod/wttr/--app.md) | Wyświetla prognozę pogody dla bieżącej lokalizacji |
| [x wttr --api](/pl/mod/wttr/--api.md) | Podaj określone parametry |
| [x wttr --unit](/pl/mod/wttr/--unit.md) | Globalnie ustaw jednostkę temperatury i prędkości wiatru; domyślnie używany jest parametr adapt(automatyczne wykrywanie) |
