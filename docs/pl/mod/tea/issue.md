---
url: /pl/mod/tea/issue.md
---
# x tea issue

zarządzanie zgłoszeniami w repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea issue ls](#x-tea-issue-ls) | Wypisz issue w repozytorium |
| [x tea issue create](#x-tea-issue-create) | Utwórz issue |
| [x tea issue edit](#x-tea-issue-edit) | Edytuj issue |
| [x tea issue close](#x-tea-issue-close) | Zamknij issue |
| [x tea issue reopen](#x-tea-issue-reopen) | Ponownie otwórz issue |


### x tea issue ls

Wypisz issue w repozytorium


- **Przykłady**:

Pokaż zamknięte issue z etykietą "bug" w repozytorium x-cmd/x-cmd

```sh
x tea issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x tea issue ls
```

### x tea issue create

Utwórz issue


- **Przykłady**:

Utwórz issue w repozytorium ollama/ollama z tytułem "A new bug" i treścią "it is a new bug"

```sh
x tea issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Użycie**:

```sh
x tea issue create
```

### x tea issue edit

Edytuj issue


- **Użycie**:

```sh
x tea issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer identyfikujący issue |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | stan issue |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--title` &lt;string&gt; | tytuł issue |
| `--ref` &lt;base&gt; | nazwa gałęzi bazowej lub .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | Treść issue |
| `--assignees` &lt;Array&gt; | Użytkownik odpowiedzialny za ten pull request |
| `--milestone` &lt;id&gt; | numer kamienia milowego |
| `--due_date` &lt;timestamp&gt; | termin realizacji |
| `--unset_due_date` | wyczyść termin realizacji |
| `--json`, `-j` | wyświetl surowe dane JSON |


### x tea issue close

Zamknij issue


- **Przykłady**:

Zamknij issue o ID 20.

```sh
x tea issue close -r x-cmd/x-cmd 20
```

- **Użycie**:

```sh
x tea issue close <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer identyfikujący zgłoszenie |


### x tea issue reopen

Ponownie otwórz issue


- **Przykłady**:

Ponownie otwórz issue o ID 20 w repozytorium x-cmd/x-cmd

```sh
x tea issue reopen -r x-cmd/x-cmd 20
```

- **Użycie**:

```sh
x tea issue reopen <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer identyfikujący zgłoszenie |
