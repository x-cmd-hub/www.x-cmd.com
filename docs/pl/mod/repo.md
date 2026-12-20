---
url: /pl/mod/repo.md
---
# x repo

Ujednolic ścieżki klonowania repozytoriów kodu dla agentów AI (domyślnie ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, współdzielone między agentami)


::: tip
O ile użytkownik nie określi inaczej lub nie obowiązuje istniejąca konwencja, umieszczaj nowe klony w domyślnym układzie — umożliwia to ponowne użycie między agentami, wyszukiwanie przez `x repo` oraz przyszłe przyspieszenie dzięki synchronizacji lub współdzielonemu cache.
:::

::: tip
Bez flagi formatu terminal interaktywny otwiera aplikację csv; potok lub przekierowanie wypisuje TSV.
:::

::: tip
Bare przechowuje stan zdalnego repozytorium (refs/remotes/origin/*), worktree stan lokalny (refs/heads/*); update pobiera do pierwszego, wykonuje fast-forward każdego worktree i wypycha jego gałąź do zdalnego; przy worktree ze zmianami lokalnymi pyta przed push (bez terminala push jest pomijany i zgłaszany).
:::

::: tip
Otwórz w tmux: `x repo t <id>` lub `x tmux repo <id>`. Sesja ma nazwę `<provider>/<owner>/<name>` (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## Przykłady

Domyślnie: rozwiąż, następnie przejdź do lokalnego repozytorium; jeśli go brak, zostanie sklonowany

```sh
x repo x-bash/repo
```

Przykład: wypisać wszystkie sklonowane repozytoria

```sh
x repo ls
```

Surowe ścieżki: format provider/org/repo, odpowiedni dla skryptów

```sh
x repo ls --raw
```

Format TSV: z nagłówkami, odpowiedni do potoków i awk

```sh
x repo ls --tsv
```

Format CSV: odpowiedni dla arkuszy i importu do bazy danych

```sh
x repo ls --csv
```

Rozwiąż owner/name na ścieżkę lokalną (owner zawiera sh, name zawiera re)

```sh
x repo which sh/re
```

which w trybie rozmycia: wiodące / obsługuje fuzzywhich

```sh
x repo which /sh/re
```

which w trybie wt: @&lt;wtname&gt; rozwiązuje się bezpośrednio na ścieżkę worktree (wtname może być gałązią / tagiem / SHA / nazwą agenta / id issue)

```sh
x repo which x-bash/repo@feat~auth
```

Jawne cd: równoważne domyślnemu x repo &lt;name&gt;

```sh
x repo cd x-bash/repo
```

skrót dla fresh: rozwiąż, następnie otwórz w edytorze fresh

```sh
x repo fe x-bash/repo
```

skrót dla code: rozwiąż, następnie otwórz w vscode; jeśli brak, zostanie sklonowany

```sh
x repo c x-bash/repo
```

skrót dla tmux: otwórz (lub utwórz) sesję :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

Wsad: rozwiąż każde id i kolejno sklonuj lub zaktualizuj

```sh
x repo update x-bash/repo x-bash/brew
```

Przygotowanie przestrzeni roboczej dla wielu repozytoriów: sklonuj lub zaktualizuj każde id i wypisz rozwiązane ścieżki dla odwołań ../&lt;sibling&gt;

```sh
x repo prepare x-bash/repo x-bash/wsl
```

Karta wyników repozytorium: 1 GraphQL (z 16 aliasowanymi licznikami wyszukiwania) + 1 REST /stats/commit_activity, wypisuje sekcje about/timeline/popularity/language/recent, w całości oparte na API — nie dotyka lokalnego klona

```sh
x repo card x-cmd/install
```

Karta wyników plus licznik linii: dodaje za kartę tabelę CODE z loc (klonuje/aktualizuje repozytorium)

```sh
x repo card --verbose jqlang/jq
```

Licznik linii: sklonuj lub zaktualizuj, a następnie policz tokei; wypisuje code/comments/blanks/files dla każdego języka posortowane według code

```sh
x repo loc jqlang/jq
```

Forma domyślna: utwórz lub dołącz worktree na gałęzi feat/auth (jeśli gałąź nie istnieje, nowa z HEAD; w przeciwnym razie dołącz)

```sh
x repo wt x-bash/repo feat/auth
```

Wypisz wszystkie worktree repozytorium (bare + domyślny wt + dodatkowe)

```sh
x repo wt ls x-bash/repo
```

Bezpieczne usuwanie (git worktree remove; rejestr worktrees/ repozytorium bare pozostaje zsynchronizowany)

```sh
x repo wt rm x-bash/repo feat/auth
```

Ponowne użyj ścieżki wt: x repo which &lt;id&gt;@&lt;wtname&gt; rozwiązuje się bezpośrednio na worktree

```sh
x repo which x-bash/repo@feat~auth
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo ls](/pl/mod/repo/ls.md) | Wypisać wszystkie sklonowane repozytoria kodu |
| [x repo which](/pl/mod/repo/which.md) | Rozwiąż owner/name lub provider/owner/name na ścieżkę lokalnego klona (wiodące / używa fuzzywhich do dopasowania rozmytego) |
| [x repo cd](/pl/mod/repo/cd.md) | Rozwiąż i przejdź do ścieżki lokalnego repozytorium (jeśli brak, zostanie sklonowany) |
| [x repo fresh](/pl/mod/repo/fresh.md) | Rozwiąż i otwórz lokalne repozytorium w edytorze fresh |
| [x repo code](/pl/mod/repo/code.md) | Rozwiąż i otwórz lokalne repozytorium w vscode (jeśli brak, zostanie sklonowany) |
| [x repo tmux](/pl/mod/repo/tmux.md) | Rozwiąż i otwórz sesję tmux (nazewnictwo jak w x tmux repo; zob. wskazówkę) |
| [x repo update](/pl/mod/repo/update.md) | Rozwiąż każde id; jeśli istnieje lokalny klon, zaktualizuj wszystkie worktree i wypchnij ich gałęzie do zdalnego, w przeciwnym razie sklonuj; przyjmuje wiele id |
| [x repo prepare](/pl/mod/repo/prepare.md) | Przygotuj lokalną przestrzeń roboczą dla wielu repozytoriów; sklonuj lub zaktualizuj każde id i wypisz rozwiązane ścieżki |
| [x repo card](/pl/mod/repo/card.md) | Wygeneruj kartę wyników repozytorium: 1 GraphQL (z 24 aliasowanymi licznikami wyszukiwania i sumami za całą historię) + 1 REST /stats/commit_activity, domyślnie --auto (tabela w TTY / YAML w potoku), wyłącznie przez API, nie dotyka lokalnego klona |
| [x repo starhistory](/pl/mod/repo/starhistory.md) | Wyświetla TSV historii gwiazdek (date	count) w TTY i dopisuje go do ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv |
| [x repo pulse](/pl/mod/repo/pulse.md) | Wyświetla TSV z migawką metryk w 9 kolumnach (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) dla 53 historycznych dat kubełków (10 rocznych + 12 miesięcznych + 31 dziennych) w TTY i dopisuje go do ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv |
| [x repo init](/pl/mod/repo/init.md) | Przenosi puste repozytorium bare ze stanu niezainicjowanego do zainicjowanego: gdy brakuje bare, tworzy go (klonuje zdalne, jeśli jest dostępne, w przeciwnym razie tworzy lokalne), tworzy minimalny README, wykonuje commit, wypycha do main, a następnie dołącza domyślny worktree |
| [x repo rm](/pl/mod/repo/rm.md) | Usuwa repozytorium: najpierw wszystkie worktree przez git worktree remove, potem bare (niebezpieczne — bare zawiera jedyną kopię commitów) |
| [x repo loc](/pl/mod/repo/loc.md) | Policz linie kodu w lokalnym klonie (tokei) |
| [x repo wt](/pl/mod/repo/wt.md) | Zarządzanie worktree: utwórz lub dołącz (domyślnie), utwórz jawnie, wypisz (ls), usuń (rm); cienka nakładka dotycząca tylko worktree, nie wykonuje fetch ani merge |
