---
url: /pl/mod/repo/card.md
---
# x repo card

Wygeneruj kartę wyników repozytorium: 1 GraphQL (z 24 aliasowanymi licznikami wyszukiwania i sumami za całą historię) + 1 REST /stats/commit_activity, domyślnie --auto (tabela w TTY / YAML w potoku), wyłącznie przez API, nie dotyka lokalnego klona


::: tip
`--verbose` deleguje do `x repo loc`: w TTY dodaje tę samą tabelę za kartę, a w YAML dodaje `loc:` / `locTotal:` / `locPath:` (przemianowane, aby nie kolidowały z własnym `total:` karty). Bez tej opcji card pozostaje ściśle oparta na API i w ogóle nie dotyka dysku.
:::

::: tip
Brak zależności od lokalnego klona: head / lastCommit i liczniki commitów pochodzą wyłącznie z API GitHuba, więc karta działa także dla repozytoriów jeszcze niesklonowanych — nie trzeba wcześniej uruchamiać `x repo <id>`.
:::

::: tip
Wyjście do potoku lub pliku to surowy YAML; dla tych pól skalarnych YAML 1.2 jest nadzbiorem JSON, więc dalsze wyciąganie przez `yq` działa, np. `x repo card x-cmd/install | yq '.popularity'`.
:::

::: tip
Sekcje YAML: `about:` (opis / licencja / strona główna / head / najnowsza wersja / moment zebrania), `timeline:` (utworzenie / ostatni commit / data ostatniego wydania), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (bajty z linguist), `recent:` (liczniki wydań / scalonych PR / otwartych PR / zamkniętych issue / otwartych issue / commitów w oknach 30d / 60d / 90d / 180d / 360d / 720d), `total:` (te same sześć metryk w całej historii repozytorium).
:::

::: tip
**Jak czytać metryki okienne**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` filtrują wszystkie według **czasu utworzenia** (`created:>since`), natomiast otwarte / scalone / zamknięte to stan **w chwili zapytania**, a nie migawka z końca okna. Zatem `last180d openPR: 47` oznacza „47 z PR otwartych w ostatnich 180 dniach jest nadal otwartych”, a nie „180 dni temu było 47 otwartych PR”. Konsekwencje: `openPR` / `openIssue` mierzą zaległość, nie strumień — rosną monotonicznie wraz z długością okna i zbiegają do bieżącej sumy otwartych pozycji (wiersz `total:`); a `mergedPR + openPR + zamknięte bez scalenia = PR utworzone w tym oknie`, przy czym te trzy są wzajemnie wykluczające się, ale nie wyczerpujące się nawzajem.
:::

::: tip
**Uwierzytelnianie GitHub**: karta potrzebuje tokenu, by działać niezawodnie (anonimowy GraphQL jest ograniczony do 60 zapytań na godzinę). Kolejność odzyskiwania tokenu: `gh auth token`, następnie `$GH_TOKEN`, następnie `$GITHUB_TOKEN`.
:::


## Przykłady

Podstawowe: domyślne --auto renderuje w TTY kolorową tabelę, a w potoku YAML (6 stałych okien plus wiersz sumy)

```sh
x repo card jqlang/jq
```

Z liczbą linii: dodaje wynik x repo loc (jedyna ścieżka dotykająca dysku)

```sh
x repo card --verbose jqlang/jq
```

Wyciągnij sekcję popularity za pomocą yq

```sh
x repo card x-cmd/install | yq '.popularity'
```

Zapisz jako YAML: --yml wymusza wyjście surowe, przekierowanie do pliku dla dalszych narzędzi

```sh
x repo card --yml x-cmd/install > card.yml
```

## Użycie

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--days` |  | Dodaj jedno okno statystyk o długości N dni (domyślnie 90; okna 30/60/180/360/720 są zawsze obecne, a zduplikowana wartość jest scalana) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tty` | Wymuś wyjście w formie kolorowej tabeli |
| `--yml` | Wymuś wyjście w surowym YAML |
| `--auto` | Automatycznie wybierz format wyjścia (domyślnie; TTY -&gt; --tty, potok/przekierowanie -&gt; --yml) |
| `--verbose`, `-v` | Dodaje liczbę linii z x repo loc (klonuje/aktualizuje repozytorium — jedyna ścieżka card dotykająca dysku) |
| `-h` | Pokaż pomoc dla card |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | Id repozytorium (np. x-cmd/install); akceptuje owner/repo, gh/owner/repo, github.com/owner/repo; końcowe @wtname jest usuwane |


### x repo card id

Id repozytorium (np. x-cmd/install); akceptuje owner/repo, gh/owner/repo, github.com/owner/repo; końcowe @wtname jest usuwane


- **Użycie**:

```sh
x repo card id
```