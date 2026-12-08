---
url: /pl/mod/repo/loc.md
---
# x repo loc

Policz linie kodu w lokalnym klonie (tokei)


::: tip
Podział pracy z `x repo card`: card działa wyłącznie przez API i w ogóle nie dotyka dysku; loc to jedyna ścieżka, która klonuje lub aktualizuje i czyta drzewo robocze. Ich statystyki językowe mierzą też różne rzeczy — `language:` w card oznacza **bajty** z GitHub linguist na domyślnej gałęzi, natomiast loc liczy **fizyczne linie** w lokalnym drzewie. linguist pomija ścieżki vendored/generated, które tokei wlicza, więc rozbieżność jest oczekiwana.
:::

::: tip
`total.code` to własne Total narzędzia tokei i **nie** równa się sumie wierszy dla poszczególnych języków: kod osadzony w innych plikach (bloki ogrodzone w Markdown, ...) wlicza się do Total, ale nie do języka gospodarza. Total jest uczciwą odpowiedzią na pytanie „ile linii ma to repozytorium”, dlatego raportowany jest w takiej postaci, a nie zastępowany zgrabniejszą wyglądowo sumą.
:::

::: tip
Brudne drzewo robocze powoduje niepowodzenie odświeżania (merge zostaje zablokowany). To nie jest śmiertelne: drzewo liczone jest w takim stanie, w jakim jest na dysku, YAML zyskuje wiersz `stale: true`, a nagłówek tabeli dostaje adnotację `(not refreshed)`. Forma `<id>@<wtname>` w ogóle nie wywołuje odświeżania — liczy ten worktree tak, jak jest.
:::


## Przykłady

Podstawowe: domyślne --auto renderuje w TTY kolorową tabelę, a w potoku YAML

```sh
x repo loc jqlang/jq
```

Wyciągnij sumę: code / comments / blanks / files za pomocą yq

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

Policz konkretny worktree: @&lt;wtname&gt; wskazuje wprost na to drzewo i pomija odświeżanie

```sh
x repo loc x-bash/repo@feat~auth
```

## Użycie

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tty` | Wymuś wyjście w formie kolorowej tabeli |
| `--yml` | Wymuś wyjście w surowym YAML |
| `--auto` | Automatycznie wybierz format wyjścia (domyślnie; TTY -&gt; --tty, potok/przekierowanie -&gt; --yml) |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | Id repozytorium; rozwiązywane tak jak w każdym innym podpoleceniu x repo — owner/repo, gh/owner/repo, rozmyte zapytanie z wiodącym / albo &lt;id&gt;@&lt;wtname&gt; dla wskazania worktree |


### x repo loc id

Id repozytorium; rozwiązywane tak jak w każdym innym podpoleceniu x repo — owner/repo, gh/owner/repo, rozmyte zapytanie z wiodącym / albo &lt;id&gt;@&lt;wtname&gt; dla wskazania worktree


- **Użycie**:

```sh
x repo loc id
```