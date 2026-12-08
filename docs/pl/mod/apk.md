---
url: /pl/mod/apk.md
---
# x apk

Narzędzie rozszerzające polecenie Alpine Package Keeper (apk).

Zapewnia interaktywny interfejs, zarządzanie serwerami lustrzanymi, ustawienia proxy, skanowanie podatności i inne.

## Przykłady

Użyj interaktywnej aplikacji, aby przeszukać wszystkie dostępne pakiety

```sh
x apk
```

Ustaw źródło lustr apk na lustro Uniwersytetu Tsinghua (TUNA)

```sh
x apk mirror set tuna
```

Wypisz dostępne źródła lustr

```sh
x apk mirror ls
```

Zainstaluj curl za pomocą apk

```sh
x apk install curl
```

Użyj OSV-Scanner, aby sprawdzić istniejące podatności w zależnościach zainstalowanych pakietów oprogramowania

```sh
x apk osv
```

Zaktualizuj listę dostępnych pakietów

```sh
x apk update
```

## Użycie

```sh
x apk [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podkomendy lub opcje `apk` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x apk osv](/pl/mod/apk/osv.md) | Użyj OSV-Scanner, aby sprawdzić istniejące podatności w zależnościach zainstalowanych pakietów oprogramowania |
| [x apk mirror](/pl/mod/apk/mirror.md) | Ustaw lustro apk dla debian/ubuntu |
| [x apk proxy](/pl/mod/apk/proxy.md) | Wyświetl lub zmień bieżący proxy używany przez apk |
| [x apk install](/pl/mod/apk/install.md) | Instalowanie narzędzi oprogramowania (w środowisku interaktywnym domyślnie używana jest interaktywna APP) |
| [x apk fz](/pl/mod/apk/fz.md) | Użyj fzf jako interaktywnego interfejsu, aby wybrać aplikacje, które chcesz zainstalować |
| [x apk ls](/pl/mod/apk/ls.md) | Wypisz zainstalowane oprogramowanie |
| [x apk la](/pl/mod/apk/la.md) | Wypisz oprogramowanie możliwe do zainstalowania |
