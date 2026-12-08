---
url: /pl/mod/cb/issue.md
---
# x cb issue

Zarządzanie zgłoszeniami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | Wypisz issue repozytorium |
| [x cb issue create](#x-cb-issue-create) | Utwórz issue |
| [x cb issue edit](#x-cb-issue-edit) | Edytuj issue |
| [x cb issue close](#x-cb-issue-close) | Zamknij issue |
| [x cb issue reopen](#x-cb-issue-reopen) | Ponownie otwórz issue |


### x cb issue ls

Wypisz issue repozytorium


- **Przykłady**:

Pokaż zamknięte issue z etykietą "bug" w repozytorium x-cmd/x-cmd

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x cb issue ls
```

### x cb issue create

Utwórz issue


- **Przykłady**:

Utwórz issue w repozytorium ollama/ollama o tytule "A new bug" i treści "it is a new bug"

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Użycie**:

```sh
x cb issue create
```

### x cb issue edit

Edytuj issue


- **Użycie**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb issue close

Zamknij issue


- **Przykłady**:

Zamknij issue o ID 20.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **Użycie**:

```sh
x cb issue close <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer identyfikujący zgłoszenie |


### x cb issue reopen

Ponownie otwórz issue


- **Przykłady**:

Ponownie otwórz issue o ID 20 w repozytorium x-cmd/x-cmd

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **Użycie**:

```sh
x cb issue reopen <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer identyfikujący zgłoszenie |
