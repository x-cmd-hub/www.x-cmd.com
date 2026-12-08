---
url: /pl/mod/repo/pulse.md
---
# x repo pulse

Wyświetla TSV z migawką metryk w 9 kolumnach (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) dla 53 historycznych dat kubełków (10 rocznych + 12 miesięcznych + 31 dziennych) w TTY i dopisuje go do ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv


::: tip
W odróżnieniu od `x repo card`: card daje przyrosty za okno (np. ile PR doszło w ostatnich 30 dniach), a pulse daje migawki dla historycznych momentów. card = przyrost, pulse = szereg.
:::

::: tip
Działa na każdym repozytorium (własność nie jest wymagana). GraphQL jest podzielone na 6 zapytań z odpowiedzią (4 grupy wyszukiwania + metadane); przebudowa to około 6 wywołań HTTP. Tryb dopisywania wypisuje tylko dzisiejszy wiersz.
:::

::: tip
Kolumna `commit` to obecnie wartość zastępcza 0 (pobieranie /stats/commit_activity zostało odłożone w tej refaktoryzacji). Podłączy je osobne zadanie.
:::

::: tip
Brak pliku = tryb przebudowy; obecność pliku = tryb dopisywania. Ponowne dopisanie tej samej daty zachowuje istniejący wiersz (deduplikacja).
:::


## Przykłady

Pierwsze uruchomienie: tryb przebudowy, zapisuje 53 migawki dat kubełków

```sh
x repo pulse x-bash/repo
```

Kolejne uruchomienia: tryb dopisywania, dodaje jeden wiersz z dzisiejszą migawką

```sh
x repo pulse x-bash/repo
```

Działa także na cudzych repozytoriach: migawki wyliczane są z przyrostów search API

```sh
x repo pulse BurntSushi/ripgrep
```

## Użycie

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h` | Pokaż pomoc dla pulse |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | Id repozytorium (np. x-cmd/install); akceptuje owner/repo, gh/owner/repo, github.com/owner/repo; końcowe @wtname jest usuwane |


### x repo pulse id

Id repozytorium (np. x-cmd/install); akceptuje owner/repo, gh/owner/repo, github.com/owner/repo; końcowe @wtname jest usuwane


- **Użycie**:

```sh
x repo pulse id
```