---
url: /pl/mod/fjo/repo.md
---
# x fjo repo

Zarządzanie repozytoriami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | Interaktywny interfejs do wyświetlania repozytoriów według właściciela |
| [x fjo repo ll](#x-fjo-repo-ll) | Interaktywny interfejs do wyświetlania repozytoriów według właściciela |
| [x fjo repo info](#x-fjo-repo-info) | Pokaż informacje o repozytorium |
| [x fjo repo cl](#x-fjo-repo-cl) | Sklonuj repozytorium |
| [x fjo repo create](#x-fjo-repo-create) | Utwórz repozytorium |
| [x fjo repo edit](#x-fjo-repo-edit) | Edytuj konfigurację repozytorium |
| [x fjo repo tag](#x-fjo-repo-tag) | Wypisz listę tagów repozytorium |
| [x fjo repo team](#x-fjo-repo-team) | Zarządzanie zespołami repozytorium |
| [x fjo repo rm](#x-fjo-repo-rm) | Usuń repozytorium |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | Zarządzanie współpracownikami repozytorium |
| [x fjo repo branch](#x-fjo-repo-branch) | Zarządzanie gałęziami repozytorium |
| [x fjo repo pr](#x-fjo-repo-pr) | Zarządzanie pull request repozytorium |
| [x fjo repo hook](#x-fjo-repo-hook) | Zarządzanie webhookami repozytorium |
| [x fjo repo release](#x-fjo-repo-release) | Zarządzanie wydaniami repozytorium |


### x fjo repo ls

Interaktywny interfejs do wyświetlania repozytoriów według właściciela



`x fjo repo ls` to połączone polecenie wielopoleceniowe dla wygodnego użycia
* `x fjo user repo ls`
* `x fjo org repo ls`



Jeśli potrzebujesz większej kontroli, użyj tych poleceń bezpośrednio


- **Przykłady**:

Wyświetl bieżące repozytoria użytkownika jako listę

```sh
x fjo repo ls
```

Wypisz repozytoria organizacji za pomocą interaktywnego interfejsu

```sh
x fjo repo ls <org_path>
```

- **Użycie**:

```sh
x fjo repo ls
```

### x fjo repo ll

Interaktywny interfejs do wyświetlania repozytoriów według właściciela


- **Użycie**:

```sh
x fjo repo ll
```

### x fjo repo info

Pokaż informacje o repozytorium


- **Użycie**:

```sh
x fjo repo info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x fjo repo cl

Sklonuj repozytorium


- **Użycie**:

```sh
x fjo repo cl|clone <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

Utwórz repozytorium



`x fjo repo create` to połączone polecenie wielopoleceniowe dla wygodnego użycia
* `x fjo user repo create`
* `x fjo org repo create`

Jeśli potrzebujesz większej kontroli lub użycia w skryptach, użyj tych poleceń bezpośrednio


- **Przykłady**:

Utwórz publiczny repozytorium o nazwie x-cmd

```sh
x fjo repo create --access public x-cmd
```

- **Użycie**:

```sh
x fjo repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

Edytuj konfigurację repozytorium


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x fjo repo edit --access private user/x-cmd
```

Zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **Użycie**:

```sh
x fjo repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x fjo repo tag

Wypisz listę tagów repozytorium


- **Użycie**:

```sh
x fjo repo tag
```

### x fjo repo team

Zarządzanie zespołami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | Wypisz listę zespołów repozytorium |
| [x fjo repo team add](#x-fjo-repo-team-add) | Dodaj zespół do repozytorium |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | Usuń zespół z repozytorium |


### x fjo repo team ls

Wypisz listę zespołów repozytorium


- **Użycie**:

```sh
x fjo repo team ls
```

### x fjo repo team add

Dodaj zespół do repozytorium


- **Przykłady**:

Dodaj zespół do repozytorium &lt;repo&gt;

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **Użycie**:

```sh
x fjo repo team add
```

### x fjo repo team rm

Usuń zespół z repozytorium


- **Przykłady**:

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **Użycie**:

```sh
x fjo repo team rm
```

### x fjo repo rm

Usuń repozytorium


- **Użycie**:

```sh
x fjo repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x fjo repo collaborator

Zarządzanie współpracownikami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | Interaktywny interfejs do wyświetlania współpracowników repozytorium |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | Tabela terminala pokazuje współpracowników repozytorium |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | Dodaj współpracownika do repozytorium |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | Edytuj rolę współpracownika repozytorium |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | Usuń współpracownika z repozytorium |


### x fjo repo collaborator ls

Interaktywny interfejs do wyświetlania współpracowników repozytorium


- **Przykłady**:

Wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt; w interaktywnym interfejsie

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **Użycie**:

```sh
x fjo repo collaborator|c ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt;' |
| `--page` &lt;num&gt; | strona docelowa |
| `--limit` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x fjo repo collaborator ll

Tabela terminala pokazuje współpracowników repozytorium


- **Przykłady**:

Wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt; w tabeli terminala

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **Użycie**:

```sh
x fjo repo collaborator|c ll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt;' |
| `--page` &lt;num&gt; | strona docelowa |
| `--limit` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x fjo repo collaborator add

Dodaj współpracownika do repozytorium


- **Przykłady**:

Dodaj współpracownika &lt;user&gt; do &lt;org&gt;/&lt;repo&gt;. A uprawnienie to push

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |
| `#n` |  |


### x fjo repo collaborator edit

Edytuj rolę współpracownika repozytorium


- **Użycie**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |


### x fjo repo collaborator rm

Usuń współpracownika z repozytorium


- **Użycie**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |
| `#n` |  |


### x fjo repo branch

Zarządzanie gałęziami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | Interaktywny interfejs do wyświetlania gałęzi repozytorium |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | Tabela terminala pokazuje gałęzie repozytorium |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | Pokaż szczegółowe informacje o gałęzi |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | Utwórz gałąź repozytorium |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | Ustaw domyślną gałąź repozytorium |


### x fjo repo branch ls

Interaktywny interfejs do wyświetlania gałęzi repozytorium


- **Przykłady**:

Używając interaktywnego interfejsu, wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

Tabela terminala pokazuje gałęzie repozytorium


- **Przykłady**:

Używając tabeli terminala, wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

Pokaż szczegółowe informacje o gałęzi


- **Przykłady**:

Wypisz szczegóły gałęzi main w repozytorium x-cmd/x-cmd

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **Użycie**:

```sh
x fjo repo branch info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x fjo repo branch create

Utwórz gałąź repozytorium


- **Użycie**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

Ustaw domyślną gałąź repozytorium


- **Użycie**:

```sh
x fjo repo branch default <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x fjo repo pr

Zarządzanie pull request repozytorium


- **Przykłady**:

Wypisz pull request w stanie otwartym

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Utworzono pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | Lista pull requestów |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | Utwórz pull request |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | Edytuj pull request |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | Pokaż informacje o pull request |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | Scalaj pull request |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | Otwórz pull request w przeglądarce |


### x fjo repo pr ls

Lista pull requestów


- **Przykłady**:

Lista pull requestów o stanie otwartym

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Użycie**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

Utwórz pull request


- **Przykłady**:

Utworzono pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Użycie**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

Edytuj pull request


- **Użycie**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

Pokaż informacje o pull request


- **Użycie**:

```sh
x fjo repo pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x fjo repo pr merge

Scalaj pull request


- **Przykłady**:

Scalaj merge typu squash pull request &lt;pr_number&gt; w &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Użycie**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

Otwórz pull request w przeglądarce


- **Użycie**:

```sh
x fjo repo pr view <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x fjo repo hook

Zarządzanie webhookami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | Wypisz webhooki repozytorium |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | Utwórz webhook repozytorium |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | Edytuj konfigurację webhooka repozytorium |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | Pokaż szczegółowe informacje o webhooku repozytorium |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | Usuń webhook repozytorium |


### x fjo repo hook ls

Wypisz webhooki repozytorium


- **Użycie**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

Utwórz webhook repozytorium


- **Użycie**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | content_type żądania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--url` &lt;url&gt; | Adres URL, na który zostaną dostarczone ładunki |
| `--type` &lt;type&gt; | typy webhooków |
| `--events` &lt;events(separator ,)&gt; | zdarzenia wyzwalające hook |
| `--branch_filter` &lt;string&gt; | filtr gałęzi |
| `--authorization_header` &lt;string&gt; | nagłówek autoryzacji |
| `--active` | Określa, czy przy wyzwoleniu webhooka wysyłane są powiadomienia |
| `--json`, `-j` | wyjście surowych danych JSON |


### x fjo repo hook edit

Edytuj konfigurację webhooka repozytorium


- **Użycie**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator webhooków |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Content_type żądania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--url` &lt;url&gt; | Adres URL, na który zostaną dostarczone ładunki |
| `--events` &lt;events(separator ,)&gt; | zdarzenia wyzwalające hook |
| `--branch_filter` &lt;string&gt; | filtr gałęzi |
| `--authorization_header` &lt;string&gt; | nagłówek autoryzacji |
| `--active` | Określa, czy powiadomienia są wysyłane po wywołaniu webhooka |
| `--json`, `-j` | wyświetlać surowe dane JSON |


### x fjo repo hook info

Pokaż szczegółowe informacje o webhooku repozytorium


- **Użycie**:

```sh
x fjo repo hook info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator webhooków |


### x fjo repo hook rm

Usuń webhook repozytorium


- **Użycie**:

```sh
x fjo repo hook rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator webhooków |


### x fjo repo release

Zarządzanie wydaniami repozytorium


- **Przykłady**:

Wypisz wszystkie wydane wersje x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

Utwórz wydanie dla tagu v0.0.1 w repozytorium x-cmd/x-cmd

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Prześlij plik &lt;file_path&gt; jako załącznik wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | Lista wydań repozytorium |
| [x fjo repo release create](#x-fjo-repo-release-create) | Utwórz wydanie repozytorium |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | Usuń wydanie repozytorium |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | Zaktualizuj informacje o wydaniu |
| [x fjo repo release info](#x-fjo-repo-release-info) | Pokaż szczegółowe informacje o repozytorium |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | Pokaż najnowsze wydanie |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | Zarządzanie załącznikami wydań repozytorium |


### x fjo repo release ls

Lista wydań repozytorium


- **Przykłady**:

Lista wszystkich wydanych wersji x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x fjo repo release ls
```

### x fjo repo release create

Utwórz wydanie repozytorium


- **Przykłady**:

Utwórz wydanie dla tagu v0.0.1

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Utwórz w gałęzi main repozytorium x-cmd/x-cmd wydanie o nazwie v1.1.0 i opisie '# v1.1.0'

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Użycie**:

```sh
x fjo repo release create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_przestrzeni&gt;/&lt;ścieżka_repozytorium&gt; |
| `--tag` &lt;tag_name&gt; | Podaj nazwę tagu |
| `--name` &lt;release_name&gt; | Nazwa wydania |
| `--body` &lt;release_desc&gt; | Opis wydania |
| `--target_commitish` &lt;target_commitish&gt; | Gałąź wydania |
| `--draft` | Czy jest to wersja robocza |
| `--prerelease` | Czy jest to wersja wstępna |
| `--json`, `-j` | Wyświetl surowe dane w formacie JSON |


### x fjo repo release rm

Usuń wydanie repozytorium


- **Przykłady**:

Usuń wydanie o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x fjo repo release rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |


### x fjo repo release edit

Zaktualizuj informacje o wydaniu


- **Przykłady**:

Edytuj wydanie o ID &lt;release_id&gt; jako wersję przedpremierową

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Użycie**:

```sh
x fjo repo release edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator wydania |


### x fjo repo release info

Pokaż szczegółowe informacje o repozytorium


- **Przykłady**:

Pokaż informacje o wydaniu o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x fjo repo release info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |


### x fjo repo release latest

Pokaż najnowsze wydanie


- **Przykłady**:

Pokaż najnowsze wydanie x-cmd/x-cmd

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

Zarządzanie załącznikami wydań repozytorium


- **Przykłady**:

Lista wszystkich zasobów załączników w wydaniu o ID &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Prześlij plik &lt;file_path&gt; jako załączniki wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Pobierz wszystkie załączniki z wydania o ID &lt;release_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | Lista załączników wydań repozytorium |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | Pobierz informacje o załączniku wydania repozytorium |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | Prześlij załącznik wydania repozytorium |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | Edytuj informacje o załączniku wydania repozytorium |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | Usuń załącznik wydania repozytorium |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | Pobierz wskazane zasoby załączników repozytorium |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | Pobierz wszystkie zasoby załączników wskazanego wydania |


### x fjo repo release attachment ls

Lista załączników wydań repozytorium


- **Przykłady**:

Lista wszystkich zasobów załączników w wydaniu o ID &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

Pobierz informacje o załączniku wydania repozytorium


- **Przykłady**:

Pokaż informacje o zasobie załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x fjo repo release attachment upload

Prześlij załącznik wydania repozytorium


- **Przykłady**:

Prześlij plik &lt;file_path&gt; jako załączniki wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do przesyłanego pliku załącznika, stdin '-' |


### x fjo repo release attachment edit

Edytuj informacje o załączniku wydania repozytorium


- **Przykłady**:

Zmień nazwy załączników w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x fjo repo release attachment rm

Usuń załącznik wydania repozytorium


- **Przykłady**:

Usuń zasób załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x fjo repo release attachment download

Pobierz wskazane zasoby załączników repozytorium


- **Przykłady**:

Pobierz zasób załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x fjo repo release attachment downloadall

Pobierz wszystkie zasoby załączników wskazanego wydania


- **Przykłady**:

Pobierz wszystkie załączniki z wydania o ID &lt;release_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Użycie**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |
