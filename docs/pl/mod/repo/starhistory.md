---
url: /pl/mod/repo/starhistory.md
---
# x repo starhistory

Wyświetla TSV historii gwiazdek (date	count) w TTY i dopisuje go do ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv


::: tip
We własnych repozytoriach: pełne przejście po stargazerach, grupowanie po dacie starredAt i maksymalny indeks dla każdej daty — odtwarza całą historię. W cudzych repozytoriach działa automatyczny tryb zapasowy: zapisywane są tylko bieżący stargazer_count i dzisiejsza data; kolejne uruchomienia budują szeregi czasowe.
:::

::: tip
Brak pliku = tryb przebudowy; obecność pliku = tryb dopisywania (pobiera bieżący stargazer_count i dodaje jeden wiersz na dzisiaj). Wielokrotne dopisanie tej samej daty zachowuje wartość największą.
:::


## Przykłady

Pierwsze uruchomienie: tryb przebudowy, pełne przejście po stargazerach, zapis całej historii do TTY i do pliku

```sh
x repo starhistory x-bash/repo
```

Kolejne uruchomienia: tryb dopisywania, dodaje jeden wiersz z dzisiejszym stargazer_count

```sh
x repo starhistory x-bash/repo
```

Wymuś przebudowę (nadpisz istniejący plik)

```sh
x repo starhistory --rebuild x-bash/repo
```

## Użycie

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--rebuild` | Wymuś pełne przejście po stargazerach i przebuduj plik (nadpisując ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv); bez tej opcji używany jest tryb dopisywania |
| `-h` | Pokaż pomoc dla starhistory |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | Id repozytorium (np. x-cmd/install); akceptuje owner/repo, gh/owner/repo, github.com/owner/repo; końcowe @wtname jest usuwane |


### x repo starhistory id

Id repozytorium (np. x-cmd/install); akceptuje owner/repo, gh/owner/repo, github.com/owner/repo; końcowe @wtname jest usuwane


- **Użycie**:

```sh
x repo starhistory id
```