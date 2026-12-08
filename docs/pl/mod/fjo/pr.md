---
url: /pl/mod/fjo/pr.md
---
# x fjo pr

Zarządzanie pull request repozytorium

## Przykłady

Wypisz pull requesty ze stanem otwartym

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Tworzy pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | Lista pull requestów |
| [x fjo pr create](#x-fjo-pr-create) | Utwórz pull request |
| [x fjo pr edit](#x-fjo-pr-edit) | Edytuj pull request |
| [x fjo pr info](#x-fjo-pr-info) | Pokaż informacje o pull request |
| [x fjo pr merge](#x-fjo-pr-merge) | Scalaj pull request |
| [x fjo pr view](#x-fjo-pr-view) | Otwórz pull request w przeglądarce |


### x fjo pr ls

Lista pull requestów


- **Przykłady**:

Lista pull requestów o stanie otwartym

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Użycie**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Filtruj pull requesty według stanu |
| `--sort` &lt;way&gt; |  | Sortuj pull requesty |
| `--labels` &lt;labels&gt; |  | etykiety issue |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--milestone` &lt;id&gt; | numer kamienia milowego |
| `--page` &lt;num&gt; | strona docelowa |
| `--limit` &lt;num&gt; | liczba danych na stronie |
| `--json`, `-j` | wypisz surowe dane JSON |
| `--csv` | wypisz dane csv |
| `--yml` | wypisz dane yml |


### x fjo pr create

Utwórz pull request


- **Przykłady**:

Utworzono pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Użycie**:

```sh
x fjo pr create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--title` &lt;title&gt; | tytuł pull request |
| `--head` &lt;branch&gt; | gałąź źródłowa |
| `--base` &lt;branch&gt; | gałąź docelowa |
| `--body` &lt;content&gt; | treść pull request |
| `--due_date` &lt;timestamp&gt; | termin |
| `--assignee` &lt;assignee&gt; | Użytkownik odpowiedzialny za ten pull request |
| `--assignees` &lt;array&gt; | Użytkownik odpowiedzialny za ten pull request |
| `--milestone` &lt;id&gt; | numer kamienia milowego |
| `--labels` &lt;labels&gt; | etykiety |
| `--json`, `-j` | wyjście surowych danych JSON |


### x fjo pr edit

Edytuj pull request


- **Użycie**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | stan pull requestu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--title` &lt;title&gt; | Tytuł pull requestu |
| `--base` &lt;branch&gt; | gałąź docelowa |
| `--body` &lt;content&gt; | treść pull requestu |
| `--due_date` &lt;timestamp&gt; | termin płatności |
| `--unset_due_date` | usuń termin płatności |
| `--assignee` &lt;assignee&gt; | użytkownik odpowiedzialny za ten pull request |
| `--assignees` &lt;array&gt; | użytkownik odpowiedzialny za ten pull request |
| `--milestone` &lt;id&gt; | numer kamienia milowego |
| `--labels` &lt;labels&gt; | etykiety |
| `--allow_maintainer_edit` | zezwól na edycję przez opiekuna |
| `--json`, `-j` | wyświetl surowe dane JSON |


### x fjo pr info

Pokaż informacje o pull request


- **Użycie**:

```sh
x fjo pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x fjo pr merge

Scalaj pull request


- **Przykłady**:

Scalaj merge typu squash pull request &lt;pr_number&gt; w &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Użycie**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | metoda scalania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--MergeCommitID` &lt;string&gt; | ID commita scalania |
| `--MergeMessageField` &lt;string&gt; | pole wiadomości o scalaniu |
| `--MergeTitleField` &lt;string&gt; | pole tytułu scalania |
| `--head_commit_id` &lt;string&gt; | ID commita głównego |
| `--force_merge` | wymuś scalanie |
| `--delete_branch_after_merge` | usuń gałąź po scalaniu |
| `--merge_when_checks_succeed` | scal po udanych testach |


### x fjo pr view

Otwórz pull request w przeglądarce


- **Użycie**:

```sh
x fjo pr view <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |
