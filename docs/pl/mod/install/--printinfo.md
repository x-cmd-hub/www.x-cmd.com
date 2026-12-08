---
url: /pl/mod/install/--printinfo.md
---
# x install --printinfo

Wypisz szczegółowe informacje i wszystkie metody instalacji oprogramowania (bez wykonywania)

## Przykłady

Wypisz szczegółowe informacje i wszystkie metody instalacji bun

```sh
x install --printinfo bun
```

Wyprowadź szczegółowe informacje o bun i wszystkie metody w formacie JSON

```sh
x install --printinfo --json bun
```

## Użycie

```sh
x install --printinfo|--cat [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa oprogramowania do wyszukania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyjście w formacie JSON (dla agentów AI) |
| `--yml` | Wyjście w formacie YAML |
