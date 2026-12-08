---
url: /pl/mod/termux.md
---
# x termux

Kompleksowe narzędzie Termux dla Androida. Zawiera:
- Zarządzanie pakietami (wrapper pkg)
- Przeglądarka właściwości systemu (wrapper getprop)
- Integrację z Termux:API (sms, bateria, głośność itd.)
- Zarządzanie dystrybucjami PRoot (uruchamianie dystrybucji Linuksa bez roota)



Uwaga: Funkcje Termux:API wymagają zainstalowania aplikacji Termux:API oraz pakietu termux-api.


::: tip Skróty:
- m = x termux (domyślny alias)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Przykłady

W środowisku termux x-cmd domyślnie używa m jako skrótu dla x termux; m to pierwsza litera słowa machine

```sh
m
```

Zainstaluj dystrybucję Ubuntu

```sh
x termux pd install ubuntu
```

Uruchom bash w dystrybucji Ubuntu

```sh
x termux prun ubuntu bash
```

Odczytaj i wypisz zawartość SMS

```sh
x termux sms ls
```

Wyślij wiadomość tekstową

```sh
x termux sms send -n <telephone number> <content>
```

Wczytaj wprowadzony tekst

```sh
x termux say <read content>
```

Wibruje urządzenie przez określony czas w milisekundach (domyślnie 200 ms).

```sh
x termux vibrate <number>
```

W środowisku termux x-cmd domyślnie używa m jako skrótu dla x termux; m to pierwsza litera słowa machine

```sh
m
```

Zainstaluj dystrybucję Ubuntu

```sh
x termux pd install ubuntu
```

Uruchom bash w dystrybucji Ubuntu

```sh
x termux prun ubuntu bash
```

Odczytaj i wypisz zawartość SMS

```sh
x termux sms ls
```

Wyślij wiadomość tekstową

```sh
x termux sms send -n <telephone number> <content>
```

Wczytaj wprowadzony tekst

```sh
x termux say <read content>
```

Wibruje urządzenie przez określony czas w milisekundach (domyślnie 200 ms).

```sh
x termux vibrate <number>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x termux pkg](/pl/mod/termux/pkg.md) | Ulepszona wersja polecenia pkg w Termux. |
| [x termux info](/pl/mod/termux/info.md) | Wyświetla informacje o Termux, uporządkowane na podstawie wyjścia polecenia termux-info. |
| [x termux prop](/pl/mod/termux/prop.md) | Wyświetla szczegółowe informacje o właściwościach systemu Termux (niemal tysiąc pozycji), uporządkowane na podstawie wyjścia polecenia getprop. |
| [x termux vibrate](/pl/mod/termux/vibrate.md) | Wibruje urządzenie przez określony czas w milisekundach (domyślnie 200 ms). |
| [x termux change-repo](/pl/mod/termux/change-repo.md) | Zmienia lustro źródeł oprogramowania Termux, aby przyspieszyć pobieranie pakietów lub rozwiązać problemy z połączeniem. |
| [x termux say](/pl/mod/termux/say.md) | Wywołuje systemowy syntezator mowy, aby odczytać wskazany tekst. |
| [x termux battery](/pl/mod/termux/battery.md) | Pokaż stan baterii |
| [x termux sms](/pl/mod/termux/sms.md) | Zarządzanie SMS w urządzeniu mobilnym. |
| [x termux vol](/pl/mod/termux/vol.md) | Pobiera lub ustawia poziom głośności urządzenia z Androidem (np. głośności multimediów lub rozmów). |
| [x termux open](/pl/mod/termux/open.md) | Otwiera pliki lub linki sieciowe. Uwaga: menedżer plików lub przeglądarkę można otworzyć i wyświetlić powiązane zasoby tylko wtedy, gdy używasz go w Termux. |
| [x termux browse](/pl/mod/termux/browse.md) | Otwiera linki sieciowe. Uwaga: przeglądarkę można otworzyć i przejść do strony tylko wtedy, gdy używasz jej w Termux. |
| [x termux prepare](/pl/mod/termux/prepare.md) | Instaluje niezbędne pakiety dla lepszego działania x-cmd w Termux |
| [x termux proot](/pl/mod/termux/proot.md) | Implementacja `chroot` w przestrzeni użytkownika, umożliwiająca nieuprzywilejowanym użytkownikom uruchamianie dystrybucji Linuksa lub izolowanych systemów plików w Termux. |
| [x termux proot-distro](/pl/mod/termux/proot-distro.md) | Menedżer dystrybucji Linuksa oparty na PRoot dla Termux, umożliwiający łatwą instalację i uruchamianie dystrybucji takich jak Ubuntu i Debian. |
| [x termux alpine](/pl/mod/termux/alpine.md) | Dystrybucja Alpine Linux, skrót dla 'x termux alp' |
| [x termux archlinux](/pl/mod/termux/archlinux.md) | Dystrybucja Arch Linux, skrót dla 'x termux arch' |
| [x termux debian](/pl/mod/termux/debian.md) | Dystrybucja Debian Linux, skrót dla 'x termux deb' |
| [x termux fedora](/pl/mod/termux/fedora.md) | Dystrybucja Fedora Linux, skrót dla 'x termux fed' |
| [x termux ubuntu](/pl/mod/termux/ubuntu.md) | Dystrybucja Ubuntu Linux, skrót dla 'x termux ubu' |
| [x termux suse](/pl/mod/termux/suse.md) | Dystrybucja SUSE Linux, skrót dla 'x termux suse' |
| [x termux prun](/pl/mod/termux/prun.md) | Wykonuje polecenie we wskazanej dystrybucji, odpowiednik `x termux pd run`. |
