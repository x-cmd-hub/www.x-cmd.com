---
url: /pl/mod/arp/cookbook-1.md
---

# x arp - Podgląd tabeli pamięci cache ARP

Moduł `x arp` wyświetla informacje z lokalnej tabeli pamięci cache ARP. Obsługuje kilka formatów wyjścia, w tym interaktywne aplikacje TUI oraz formaty CSV i TSV, dzięki czemu możesz przeglądać i analizować dane z tabeli ARP na różne sposoby.

## Szybki start

Najprostszy sposób użycia to uruchomienie polecenia `x arp`:

```bash
x arp
```

::: tip
To polecenie jest równoważne `x arp --auto`. System automatycznie wybiera tryb wyjścia na podstawie tego, czy stdout jest podłączony do terminala (tty): jeśli tak, uruchamia interaktywną aplikację TUI (`--app`); w przeciwnym razie wypisuje dane w formacie TSV (`--tsv`).
:::

## Opcje formatu wyjścia

`x arp` udostępnia różne opcje formatu wyjścia, aby zaspokoić odmienne potrzeby:

:::: ul
::: li **`--app` (interaktywne TUI)**
Pokazuje tabelę ARP w TUI, gdy stdout jest terminalem — w takiej sytuacji to domyślny tryb.
:::
::: li **`--tsv` / `-t`**
Wypisuje TSV do arkuszy kalkulacyjnych lub skryptów. Nagłówki: `ip, mac, if, suspicious, scope, type, vendor`.
:::
::: li **`--csv` / `-c`**
To samo co TSV, ale z rozdzielaczem przecinków.
:::
::: li **`--raw` / `-r`**
Wypisuje surowe dane ARP.
:::
::::

## Opcje zaawansowane

Poza podstawowymi opcjami formatu wyjścia `x arp` udostępnia kilka opcji zaawansowanych:

:::: ul
::: li **`--all` / `-a`**
Wypisuje wszystkie wpisy, w tym wiersze MAC ze statusem `incomplete` (domyślnie część z nich jest ukryta).
:::
::: li **`--no-vendor` / `-n`**
Pomija rozpoznawanie producentów, co daje cichsze i szybsze wyjście.
:::
::::

## Przykłady

Oto kilka przykładów poleceń `x arp`:

:::: ul
::: li **Podgląd tabeli ARP w interaktywnym trybie TUI**

```bash
x arp --app
```
:::
::: li **Wyjście tabeli ARP w formacie TSV**

```bash
x arp --tsv
```
:::
::: li **Wyjście tabeli ARP w formacie CSV ze wszystkimi wpisami**

```bash
x arp --csv --all
```
:::
::: li **Wyjście tabeli ARP w formacie surowym bez informacji o producencie**

```bash
x arp --raw --no-vendor
```
:::
::::

## Więcej informacji

Odwiedź [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp), aby dowiedzieć się więcej.
