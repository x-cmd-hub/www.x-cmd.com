---
url: /pl/mod/gh/pr.md
---
# x gh pr

zarządzanie pull request w repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | Wypisz pull requesty |
| [x gh pr merge](#x-gh-pr-merge) | Scal pull request |
| [x gh pr create](#x-gh-pr-create) | Utwórz pull request |
| [x gh pr edit](#x-gh-pr-edit) | Edytuj pull request |
| [x gh pr info](#x-gh-pr-info) | Pokaż informacje o pull requestcie |


### x gh pr ls

Wypisz pull requesty


- **Przykłady**:

Wypisz otwarte PR w repozytorium ollama/ollama

```sh
x gh pr ls --repo ollama/ollama
```

Wypisz zamknięte PR w repozytorium ollama/ollama

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **Użycie**:

```sh
x gh pr ls
```

### x gh pr merge

Scal pull request


- **Przykłady**:

Wykonaj squash merge pull request o ID 1 z repozytorium `x-cmd/x-cmd`

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **Użycie**:

```sh
x gh pr merge <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gh pr create

Utwórz pull request


- **Przykłady**:

Tworzy nowy PR w repozytorium x-cmd-pkg/x-cmd-pkg z tytułem "fix bug", opisem "fix a bug", z gałęzi `my_branch` do `main`.

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **Użycie**:

```sh
x gh pr create
```

### x gh pr edit

Edytuj pull request


- **Przykłady**:

Zmienia tytuł pull request o numerze 1 na "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **Użycie**:

```sh
x gh pr edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gh pr info

Pokaż informacje o pull requestcie


- **Przykłady**:

Wyświetl pull request o numerze 1 w repozytorium ollama/ollama

```sh
x gh pr info --repo ollama/ollama 1
```

- **Użycie**:

```sh
x gh pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |
