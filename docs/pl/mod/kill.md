---
url: /pl/mod/kill.md
---
# x kill

Ulepszona komenda kill z rekurencyjnym kończeniem procesów, kończeniem według portu, listowaniem sygnałów i nie tylko

## Przykłady

Wyświetl wszystkie sygnały dostępne w bieżącym systemie za pomocą TUI

```sh
x kill -l
```

Wypisz wszystkie sygnały w formacie JSON

```sh
x kill -l --json
```

Zakończ wszystkie procesy nasłuchujące na portach 80 i 443

```sh
x kill byport
```

Ostrożnie: rekurencyjnie zakończ proces 1234 i wszystkie jego procesy podrzędne

```sh
x kill tree 1234
```

Ostrożnie: rekurencyjnie zakończ proces 1234 sygnałem KILL

```sh
x kill tree -s KILL 1234
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x kill --ls](/pl/mod/kill/--ls.md) | Wypisz dostępne sygnały |
| [x kill byport](/pl/mod/kill/byport.md) | Zakończ procesy według portu (obecnie obsługiwane są tylko porty 80/443) |
| [x kill byfp](/pl/mod/kill/byfp.md) | Zakończ procesy po weryfikacji odcisku |
| [x kill tree](/pl/mod/kill/tree.md) | Rekurencyjnie zakończ proces i wszystkie jego procesy podrzędne |
