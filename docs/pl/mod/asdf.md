---
url: /pl/mod/asdf.md
---
# x asdf

asdf to rozszerzalny menedżer wersji obsługujący instalowanie różnych środowisk programistycznych i narzędzi, takich jak Ruby, Node.js, Elixir i Erlang.


::: tip
Ekosystem asdf opiera się na poleceniach git, więc jeśli git nie jest dostępny w Twoim środowisku, instalowanie niektórych programów za pomocą asdf może się nie powieść.
:::

::: tip Moduł asdf obsługuje teraz wersje asdf przepisane w Go (v0.16.0 i nowsze).
W porównaniu z wcześniejszą implementacją opartą na Bashu (taką jak v0.15.0 i starsze) nowa wersja wprowadza znaczne zmiany strukturalne.

Użytkownikom zaleca się przeczytanie oficjalnego przewodnika aktualizacji, aby zapewnić płynne przejście: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Przykłady

Otwórz interaktywną aplikację, wyszukaj oprogramowanie i przejdź do instalacji

```sh
x asdf
```

Zainstaluj i używaj Node.js w środowisku globalnym

```sh
x asdf use nodejs
```

Odinstaluj zainstalowany Node.js

```sh
x asdf unuse nodejs
```

Dezaktywuj asdf, aby oprogramowanie zainstalowane przez asdf nie mogło być uruchamiane bezpośrednio

```sh
x asdf --deactivate
```

## Użycie

```sh
x asdf [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podpolecenia lub opcje `asdf` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x asdf --install](/pl/mod/asdf/--install.md) | Zainstaluj określoną wersję asdf |
| [x asdf --uninstall](/pl/mod/asdf/--uninstall.md) | Odinstaluj asdf i usuń powiązane dane (katalog .asdf w katalogu HOME). |
| [x asdf --activate](/pl/mod/asdf/--activate.md) | Aktywuj asdf, aby oprogramowanie zainstalowane globalnie mogło być uruchamiane bezpośrednio |
| [x asdf --deactivate](/pl/mod/asdf/--deactivate.md) | Po dezaktywowaniu asdf nowa powłoka nie wczyta automatycznie zmiennych środowiskowych asdf, takich jak PATH. Oznacza to, że oprogramowanie zainstalowane globalnie przez asdf będzie niedostępne. |
| [x asdf --upgrade](/pl/mod/asdf/--upgrade.md) | Zaktualizuj Asdf do najnowszej wersji |
| [x asdf ls](/pl/mod/asdf/ls.md) | Wypisz zainstalowane oprogramowanie |
| [x asdf lr](/pl/mod/asdf/lr.md) | Wypisz oprogramowanie możliwe do instalacji |
| [x asdf use](/pl/mod/asdf/use.md) | Pobierz wtyczkę wskazanego pakietu, zainstaluj wskazaną wersję i ustaw ją jako wersję globalną. (Rozszerzona funkcja, odpowiednik plugin add + install + set --home) |
| [x asdf unuse](/pl/mod/asdf/unuse.md) | Odinstaluj wskazany pakiet i usuń jego wtyczkę. (odpowiednik plugin remove) |
| [x asdf ddgo](/pl/mod/asdf/ddgo.md) | Szukaj informacji o oprogramowaniu w oficjalnych repozytoriach GitHub za pomocą DuckDuckGo |
| [x asdf ddgoai](/pl/mod/asdf/ddgoai.md) | Podsumuj listę treści o oprogramowaniu asdf za pomocą DuckDuckGo i modułu AI |
| [x asdf --](/pl/mod/asdf/--.md) | Uruchom polecenie asdf bezpośrednio |
