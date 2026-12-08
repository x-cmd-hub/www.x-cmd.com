---
url: /pl/mod/hash/assert.md
---
# x hash assert

Zweryfikuj sumę pliku względem oczekiwanej wartości (algorytm wykrywany automatycznie na podstawie długości). Zgodność lub niezgodność jest pokazywana w wyjściu dziennika. Zwraca 0 przy zgodności i 1 przy niezgodności. "verify" jest aliasem dla "assert".

## Użycie

```sh
x hash assert|verify <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do pliku |
| `#2` | Oczekiwana wartość sumy (32/64/128 znaków dla MD5/SHA256/SHA512) |
