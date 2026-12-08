---
url: /pl/mod/hash/match.md
---
# x hash match

Po cichu porównaj sumę pliku z oczekiwaną wartością (dla skryptów). Zwraca 0 przy zgodności, 1 przy niezgodności, 2 gdy algorytm jest nieznany. Bez wyjścia.

## Użycie

```sh
x hash match <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |
| `#2` | Oczekiwana wartość sumy (32/64/128 znaków dla MD5/SHA256/SHA512) |
