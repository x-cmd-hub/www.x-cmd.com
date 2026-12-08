---
url: /pl/mod/repo/wt.md
---
# x repo wt

Zarządzanie worktree: utwórz lub dołącz (domyślnie), utwórz jawnie, wypisz (ls), usuń (rm); cienka nakładka dotycząca tylko worktree, nie wykonuje fetch ani merge

## Przykłady

Domyślnie: utwórz lub dołącz na feat/auth (jeśli gałąź nie istnieje, nowa z HEAD; w przeciwnym razie dołącz)

```sh
x repo wt x-bash/repo feat/auth
```

Wypisz worktree: bare + domyślny wt + dodatkowe

```sh
x repo wt ls x-bash/repo
```

Bezpieczne usuwanie przez git worktree remove; nigdy nie uruchamiaj rm -rf bezpośrednio

```sh
x repo wt rm x-bash/repo feat/auth
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | Utwórz worktree dla &lt;id&gt; na gałęzi &lt;branch&gt; (forma jawna); równoważne domyślnemu x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | Wypisz wszystkie worktree repozytorium &lt;id&gt; (bare + domyślny wt + dodatkowe; sam bare nie pojawia się w git worktree list) |
| [x repo wt rm](#x-repo-wt-rm) | Bezpieczne usuwanie worktree dla &lt;branch&gt; na &lt;id&gt;; używa git worktree remove i synchronizuje rejestr worktrees/ repozytorium bare; nigdy nie uruchamiaj rm -rf bezpośrednio |


### x repo wt create

Utwórz worktree dla &lt;id&gt; na gałęzi &lt;branch&gt; (forma jawna); równoważne domyślnemu x repo wt &lt;id&gt; &lt;branch&gt;


- **Użycie**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Id repozytorium; przyjmuje rozmyte zapytanie z wiodącym / |
| `#2` | Gałąź, na której utworzony lub dołączony zostanie worktree; jeśli nie istnieje, utworzona z HEAD, w przeciwnym razie dołączona |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h` | Pokaż pomoc dla create |


### x repo wt ls

Wypisz wszystkie worktree repozytorium &lt;id&gt; (bare + domyślny wt + dodatkowe; sam bare nie pojawia się w git worktree list)


- **Użycie**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Id repozytorium; przyjmuje rozmyte zapytanie z wiodącym / |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h` | Pokaż pomoc dla ls |


### x repo wt rm

Bezpieczne usuwanie worktree dla &lt;branch&gt; na &lt;id&gt;; używa git worktree remove i synchronizuje rejestr worktrees/ repozytorium bare; nigdy nie uruchamiaj rm -rf bezpośrednio


- **Użycie**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Id repozytorium; przyjmuje rozmyte zapytanie z wiodącym / |
| `#2` | Nazwa gałęzi usuwanego worktree; musi odpowiadać podłączonemu worktree, w przeciwnym razie git zgłasza błąd |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h` | Pokaż pomoc dla rm |
