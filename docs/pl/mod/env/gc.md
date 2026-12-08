---
url: /pl/mod/env/gc.md
---
# x env gc

Odinstalowuje wskazany pakiet (jeśli istnieje), nie wpływając na aktywne pakiety ani zależności, a następnie usuwa osierocone pakiety, zwalniając miejsce na dysku.

## Przykłady

Interaktywny wybór wskazanego pakietu pkg do czyszczenia

```sh
x env gc
```

Usuń yq, jq i usuń inne pakiety nadające się do recyklingu. q

```sh
x env gc yq jq
```

## Użycie

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--force` | Wymuś wykonanie mechanizmu recyklingu |
