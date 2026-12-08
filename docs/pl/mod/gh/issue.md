---
url: /pl/mod/gh/issue.md
---
# x gh issue

zarządzanie zgłoszeniami w repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | Lista issue repozytorium |
| [x gh issue close](#x-gh-issue-close) | Zamknij issue |
| [x gh issue create](#x-gh-issue-create) | Utwórz issue |
| [x gh issue edit](#x-gh-issue-edit) | Edytuj issue |
| [x gh issue reopen](#x-gh-issue-reopen) | Ponownie otwórz issue |


### x gh issue ls

Lista issue repozytorium


- **Przykłady**:

Pokaż zamknięte issue z etykietą "bug" w repozytorium x-cmd/x-cmd

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh issue ls
```

### x gh issue close

Zamknij issue


- **Przykłady**:

Zamknij issue o ID 20.

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Użycie**:

```sh
x gh issue close <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer identyfikujący issue |


### x gh issue create

Utwórz issue


- **Przykłady**:

Utworzono issue w repozytorium x-cmd/x-cmd z tytułem "A new bug", treścią "it is a new bug" i etykietą "bug"

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **Użycie**:

```sh
x gh issue create
```

### x gh issue edit

Edytuj issue


- **Użycie**:

```sh
x gh issue edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer identyfikujący issue |


### x gh issue reopen

Ponownie otwórz issue


- **Przykłady**:

Ponownie otwórz issue o ID 20 w repozytorium x-cmd/x-cmd

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Użycie**:

```sh
x gh issue reopen <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer identyfikujący issue |
