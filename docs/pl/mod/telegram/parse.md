---
url: /pl/mod/telegram/parse.md
---
# x telegram parse

Przetwarzaj wiadomości Telegram i automatycznie pobieraj pliki multimedialne

## Przykłady

Przetwarzaj rekordy wiadomości od wiersza 1 do 10 dla czatu -967810017

```sh
x telegram parse -967810017 1:10
```

Przetwarzaj rekordy wiadomości od wiersza 5 dla czatu -967810017

```sh
x telegram parse -967810017 5
```

## Użycie

```sh
x telegram parse <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator czatu lub kanału Telegram |
| `#2` | Zakres wierszy wiadomości w formacie start:end lub start |
