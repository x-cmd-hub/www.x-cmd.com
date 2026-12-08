---
url: /pl/mod/ncdu.md
---
# x ncdu

ncdu (NCurses Disk Usage) to analizator wykorzystania dysku z interfejsem użytkownika w trybie tekstowym.

Ten moduł preferuje korzystanie z lokalnego polecenia 'ncdu'. Jeśli nie jest obecne, moduł pobierze 'ncdu' przez 'pkg', uruchomi je bezpośrednio bez instalacji i nie zmieni Twojego środowiska ani zależności systemowych.

## Przykłady

Użyj 'ncdu', aby zobaczyć wykorzystanie dysku w bieżącym katalogu.

```sh
x ncdu
```

Równoważne poleceniu 'ncdu -h'

```sh
x ncdu -- -h
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ncdu --](/pl/mod/ncdu/--.md) | Uruchom polecenie 'ncdu' bezpośrednio |
