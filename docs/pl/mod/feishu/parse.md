---
url: /pl/mod/feishu/parse.md
---
# x feishu parse

Przetwarzaj wiadomości Feishu z automatycznym pobieraniem plików multimedialnych

## Przykłady

Przetwórz zapisy wiadomości od wiersza 1 do 10 dla czatu oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 1:10
```

Przetwórz zapisy wiadomości od wiersza 5 dla czatu oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 5
```

## Użycie

```sh
x feishu parse <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator czatu Feishu lub identyfikator rozmowy |
| `#2` | Zakres wierszy wiadomości w formacie start:end lub start |
