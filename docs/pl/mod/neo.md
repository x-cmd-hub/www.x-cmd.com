---
url: /pl/mod/neo.md
---
# x neo

Neofetch to zaktualizowana wersja screenfetch, gdzie "neo" oznacza "new".

X-CMD interpretuje to jako Neo (z Matrixy). Domyślna

podkomenda "fetch" oferuje funkcjonalność podobną do neofetch.



W dłuższej perspektywie neo stanie się agentem AI, który pomoże użytkownikom

zarządzać swoim systemem operacyjnym i go rozumieć na podstawie informacji

o systemie. Wkrótce udostępnimy "x neo chat" dla interaktywnej pomocy

w systemie operacyjnym.



Obecnie wyświetla system operacyjny, jądro, czas działania, pakiety, powłokę,

środowisko pulpitu, menedżera okien, procesor, GPU, pamięć i inne informacje

o systemie wraz z logo dystrybucji w sztuce ASCII.

Obsługuje zarówno standardowe, jak i duże logo w sztuce ASCII, kilka

trybów wyświetlania (mini/std/all/llm/ui) oraz konfigurowalne widżety

informacji.


::: tip Użyj 'x neo logo ls', aby zobaczyć wszystkie obsługiwane logo dystrybucji
Użyj 'x neo logo large &lt;name&gt;', aby wyświetlić dużą sztukę ASCII

Użyj 'x neo --cfg', aby skonfigurować zachowanie przy starcie
:::


## Przykłady

Wyświetl informacje o systemie z ustawieniami domyślnymi

```sh
x neo
```

Pokaż wszystkie dostępne informacje o systemie

```sh
x neo fetch --all
```

Wypisz wszystkie obsługiwane logo dystrybucji

```sh
x neo logo ls
```

Wydrukuj logo Arch Linux w sztuce ASCII

```sh
x neo logo print arch
```

Wydrukuj duże logo Arch Linux

```sh
x neo logo large arch
```

Pokaż minimalne informacje o systemie

```sh
x neo fetch --mini
```

Wyświetl informacje o systemie bez logo

```sh
x neo fetch --no-logo
```

Skonfiguruj zachowanie przy starcie

```sh
x neo --cfg
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x neo fetch](/pl/mod/neo/fetch.md) | Wyświetl informacje o systemie (domyślne polecenie) |
| [x neo logo](/pl/mod/neo/logo.md) | Operacje na logo - drukowanie logo w sztuce ASCII |
| [x neo update](/pl/mod/neo/update.md) | Zaktualizuj moduł neo |
| [x neo boot](/pl/mod/neo/boot.md) | Operacje uruchamiania dla wyświetlania przy starcie |
| [x neo fastfetch](/pl/mod/neo/fastfetch.md) | Uruchom polecenie fastfetch |
| [x neo --cfg](/pl/mod/neo/--cfg.md) | Skonfiguruj ustawienia neo (tryby uruchamiania, tmux i ssh) |
