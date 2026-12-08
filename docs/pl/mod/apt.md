---
url: /pl/mod/apt.md
---
# x apt

Narzędzie rozszerzające polecenie apt w Debianie/Ubuntu.

Zapewnia interaktywny interfejs, zarządzanie serwerami lustrzanymi, ustawienia proxy, skanowanie podatności i więcej.

Opakowuje polecenia wymagające uprawnień sudo, aby zapewnić jednolity format `x apt <subcmd>`.

## Przykłady

Użyj aplikacji interaktywnej, aby wyszukać wszystkie dostępne pakiety

```sh
x apt
```

Ustaw źródło lustra apt na lustro Uniwersytetu Tsinghua (TUNA)

```sh
x apt mirror set tuna
```

Wypisz dostępne źródła lustrzane

```sh
x apt mirror ls
```

Zainstaluj curl za pomocą apt

```sh
x apt install curl
```

Użyj OSV-Scanner do sprawdzenia znanych podatności w zależnościach zainstalowanych pakietów oprogramowania

```sh
x apt osv
```

Zaktualizuj listę dostępnych pakietów

```sh
x apt update
```

## Użycie

```sh
x apt [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza podpolecenia lub opcje `apt` |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x apt osv](/pl/mod/apt/osv.md) | Użyj OSV-Scanner do sprawdzenia znanych podatności w zależnościach zainstalowanych pakietów oprogramowania |
| [x apt mirror](/pl/mod/apt/mirror.md) | Skonfiguruj lustro apt dla Debiana/Ubuntu |
| [x apt proxy](/pl/mod/apt/proxy.md) | Pokaż lub zmień bieżący proxy używany przez apt |
| [x apt fz](/pl/mod/apt/fz.md) | Użyj fzf jako interaktywnego interfejsu, aby wybrać aplikacje do instalacji |
| [x apt install](/pl/mod/apt/install.md) | Instalowanie oprogramowania lub aplikacji |
| [x apt ls](/pl/mod/apt/ls.md) | Wypisz zainstalowane oprogramowanie |
| [x apt la](/pl/mod/apt/la.md) | Wypisz oprogramowanie możliwe do zainstalowania, równoważne `x apt ls -A` |
