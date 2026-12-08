---
url: /pl/mod/uptime.md
---
# x uptime

Ulepszona komenda `uptime` ze strukturalnym wyjściem YAML.

Wyświetla czas działania systemu, zalogowanych użytkowników i średnie obciążenie (1/5/15 min).

Obsługuje natywne backendy uptime, busybox i cosmo (dla Windows).



Średnie obciążenie pokazuje, jak zajęty jest system - liczbę procesów

oczekujących na procesor lub operacje I/O. Trzy wartości pokazują trend

krótkoterminowy (1 min), średnioterminowy (5 min) i długoterminowy (15 min).


::: tip Windows nie ma natywnego uptime. x uptime automatycznie używa pliku wykonywalnego cosmo.
Więcej informacji o cosmo: `x cosmo -h`.
:::


## Przykłady

Pokaż czas działania i obciążenie w formacie YAML (domyślnie)

```sh
x uptime
```

Pokaż surowe wyjście polecenia uptime

```sh
x uptime --raw
```

Wypisz czas działania w sekundach

```sh
x uptime get
```

Wypisz skumulowane sekundy bezczynności od startu (suma wszystkich rdzeni)

```sh
x uptime idle
```

Pokaż czas działania, liczbę rdzeni i procent bezczynności

```sh
x uptime summary
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x uptime get](/pl/mod/uptime/get.md) | Wypisz czas działania systemu w sekundach |
| [x uptime get_](/pl/mod/uptime/get_.md) | Interfejs wewnętrzny, zwraca czas działania w sekundach przez zmienną x_ |
| [x uptime idle](/pl/mod/uptime/idle.md) | Wypisz skumulowane sekundy bezczynności od startu (suma wszystkich rdzeni) |
| [x uptime idle_](/pl/mod/uptime/idle_.md) | Interfejs wewnętrzny, zwraca sekundy bezczynności przez zmienną x_ |
| [x uptime summary](/pl/mod/uptime/summary.md) | Pokaż czas działania systemu, liczbę rdzeni CPU i procent bezczynności |
