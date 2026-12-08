---
url: /pl/mod/ccal/tiaoxiu.md
---
# x ccal tiaoxiu

Wyświetl nadchodzące święta, weekendy i dni robocze za od wskazanej daty.



Pola wyjścia: data, dzień tygodnia, xiuxi (假/工/休), powód
- 假 = święto (święto ustawowe lub weekend sąsiadujący ze świętem)
- 工 = dzień roboczy (przeniesiony dzień pracy)
- 休 = dzień odpoczynku (zwykły weekend)


::: tip
TTY wypisuje kolorową tabelę / Pipe wypisuje TSV
:::


## Przykłady

Wyświetl harmonogram urlopów na najbliższe 30 dni

```sh
x ccal tiaoxiu -n 30
```

Wyświetl święta i weekendy w ciągu całego roku

```sh
x ccal tiaoxiu -n 365 2026-01
```

Pokaż tylko święta i dni robocze, pomiń zwykły odpoczynek weekendowy

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

## Użycie

```sh
x ccal tiaoxiu [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Data początkowa (RRRR-MM-DD, domyślnie dzisiaj) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-n`, `--count` | Liczba dni do przeglądnięcia w przód (domyślnie 50) |
| `--hide-plain-rest` | Pomiń zwykłe weekendy (休), pokazuj tylko święta (假) i dni robocze za (工) |
| `--yml` | Wyjście w formacie listy YML. |
| `--tsv` | Wyjście w formacie TSV (wartości oddzielone tabulatorami) |
| `--csv` | Wyjście w formacie CSV (wartości oddzielone przecinkami) |
| `--tty` | Wymuś tryb TTY (wyjście tabelaryczne) |
