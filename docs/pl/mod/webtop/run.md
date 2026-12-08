---
url: /pl/mod/webtop/run.md
---
# x webtop run

Utwórz i uruchom nowy kontener z obrazu webtop

## Przykłady

Utwórz kontener z systemem pulpitu ubuntu-kde z obrazu webtop

```sh
x webtop container run ubuntu-kde
```

Utwórz kontener ubuntu-kde i ustaw 007 jako sufiks kontenera

```sh
x webtop container run --name 007 ubuntu-kde
```

Utwórz kontener ubuntu-kde i ustaw go na korzystanie z portu 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Użycie

```sh
x webtop run <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | obraz webtop |
