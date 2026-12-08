---
url: /pl/mod/pacman.md
---
# x pacman

Poprawia wygodę pracy z pacman w wierszu poleceń dzięki interaktywnemu UI, zarządzaniu serwerami lustrzanymi i konfiguracji proxy

## Przykłady

Wyszukuj i instaluj oprogramowanie za pomocą aplikacji interaktywnej.

```sh
x pacman
```

Zainstaluj fzf.

```sh
x pacman install fzf
```

Zaktualizuj dane lokalne i zaktualizuj system.

```sh
x pacman -Syu
```

Przejrzyj dokumentację pomocy natywnej komendy pacman.

```sh
x pacman -- -h
```

## Użycie

```sh
x pacman [FLAGS] [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza podkomendy lub opcje `pacman` |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--runmain`, `--` | Uruchom polecenie pacman bezpośrednio. |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pacman install](/pl/mod/pacman/install.md) | Instalowanie oprogramowania (w środowisku interaktywnym domyślnie używana jest interaktywna aplikacja APP). |
| [x pacman browse](/pl/mod/pacman/browse.md) | Otwórz wiki pacman w przeglądarce |
| [x pacman ls](/pl/mod/pacman/ls.md) | Wyświetl zainstalowane oprogramowanie |
| [x pacman la](/pl/mod/pacman/la.md) | Wyświetl oprogramowanie możliwe do zainstalowania |
| [x pacman proxy](/pl/mod/pacman/proxy.md) | Wyświetl lub zmień bieżący proxy używany przez pacman |
| [x pacman mirror](/pl/mod/pacman/mirror.md) | Wyświetl lub zmień bieżący serwer lustrzany używany przez pacman |
