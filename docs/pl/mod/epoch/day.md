---
url: /pl/mod/epoch/day.md
---
# x epoch day

Bieżąca całkowita numer dnia (epoch/86400, stała w ciągu tego samego dnia)

## Przykłady

Przykład: bieżąca całkowita numer dnia

```sh
x epoch day
```

Przykład: użyj numeru dnia jako segmentu ścieżki (dobre do archiwów dzielonych według dni)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## Użycie

```sh
x epoch day|day_
```