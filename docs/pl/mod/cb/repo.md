---
url: /pl/mod/cb/repo.md
---
# x cb repo

Zarządzanie repozytoriami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | Interaktywny interfejs do wyświetlania repozytoriów właściciela |
| [x cb repo ll](#x-cb-repo-ll) | Tabela terminala do wyświetlania repozytoriów właściciela |
| [x cb repo info](#x-cb-repo-info) | Pokaż informacje o repozytorium |
| [x cb repo cl](#x-cb-repo-cl) | Sklonuj repozytorium |
| [x cb repo create](#x-cb-repo-create) | Utwórz repozytorium |
| [x cb repo edit](#x-cb-repo-edit) | Edytuj konfigurację repozytorium |
| [x cb repo tag](#x-cb-repo-tag) | Wypisz listę tagów repozytorium |
| [x cb repo team](#x-cb-repo-team) | Zarządzanie zespołami repozytorium |
| [x cb repo rm](#x-cb-repo-rm) | Usuń repozytorium |
| [x cb repo collaborator](#x-cb-repo-collaborator) | Zarządzanie współpracownikami repozytorium |
| [x cb repo branch](#x-cb-repo-branch) | Zarządzanie gałęziami repozytorium |
| [x cb repo pr](#x-cb-repo-pr) | Zarządzanie pull requestami repozytorium |
| [x cb repo hook](#x-cb-repo-hook) | Zarządzanie webhookami repozytorium |
| [x cb repo release](#x-cb-repo-release) | Zarządzanie wydaniami repozytorium |


### x cb repo ls

Interaktywny interfejs do wyświetlania repozytoriów właściciela



`x cb repo ls` to cukier składniowy łączący wiele poleceń dla wygodnego użycia
* `x cb user repo ls`
* `x cb org repo ls`



Jeśli potrzebujesz większej kontroli, użyj tych poleceń


- **Przykłady**:

Wyświetl bieżące repozytoria użytkownika jako listę

```sh
x cb repo ls
```

Wypisz repozytoria organizacji za pomocą interaktywnego interfejsu

```sh
x cb repo ls <org_path>
```

- **Użycie**:

```sh
x cb repo ls
```

### x cb repo ll

Tabela terminala do wyświetlania repozytoriów właściciela


- **Użycie**:

```sh
x cb repo ll
```

### x cb repo info

Pokaż informacje o repozytorium


- **Użycie**:

```sh
x cb repo info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x cb repo cl

Sklonuj repozytorium


- **Użycie**:

```sh
x cb repo cl|clone <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;właściciel&gt;/&lt;repozytorium&gt; |


### x cb repo create

Utwórz repozytorium



`x cb repo create` to cukier składniowy łączący wiele poleceń dla wygodnego użycia
* `x cb user repo create`
* `x cb org repo create`

Jeśli potrzebujesz większej kontroli lub użycia w skryptach, użyj tych poleceń


- **Przykłady**:

Utwórz publiczny repozytorium o nazwie x-cmd

```sh
x cb repo create --access public x-cmd
```

- **Użycie**:

```sh
x cb repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

Edytuj konfigurację repozytorium


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x cb repo edit --access private user/x-cmd
```

Zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **Użycie**:

```sh
x cb repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x cb repo tag

Wypisz listę tagów repozytorium


- **Użycie**:

```sh
x cb repo tag
```

### x cb repo team

Zarządzanie zespołami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | Wypisz listę zespołów repozytorium |
| [x cb repo team add](#x-cb-repo-team-add) | Dodaj zespół do repozytorium |
| [x cb repo team rm](#x-cb-repo-team-rm) | Usuń zespół z repozytorium |


### x cb repo team ls

Wypisz listę zespołów repozytorium


- **Użycie**:

```sh
x cb repo team ls
```

### x cb repo team add

Dodaj zespół do repozytorium


- **Przykłady**:

Dodaj zespół do repozytorium &lt;repo&gt;

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **Użycie**:

```sh
x cb repo team add
```

### x cb repo team rm

Usuń zespół z repozytorium


- **Przykłady**:

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **Użycie**:

```sh
x cb repo team rm
```

### x cb repo rm

Usuń repozytorium


- **Użycie**:

```sh
x cb repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x cb repo collaborator

Zarządzanie współpracownikami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | Interaktywny interfejs do wyświetlania współpracowników repozytorium |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | Tabela terminala do wyświetlania współpracowników repozytorium |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | Dodaj współpracownika do repozytorium |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | Edytuj rolę współpracownika repozytorium |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | Usuń współpracownika z repozytorium |


### x cb repo collaborator ls

Interaktywny interfejs do wyświetlania współpracowników repozytorium


- **Przykłady**:

Wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt; za pomocą interaktywnego interfejsu

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **Użycie**:

```sh
x cb repo collaborator|c ls [FLAGS]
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


### x cb repo collaborator ll

Tabela terminala do wyświetlania współpracowników repozytorium


- **Przykłady**:

Wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt; za pomocą tabeli terminala

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **Użycie**:

```sh
x cb repo collaborator|c ll [FLAGS]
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


### x cb repo collaborator add

Dodaj współpracownika do repozytorium


- **Przykłady**:

Dodaj współpracownika &lt;user&gt; do &lt;org&gt;/&lt;repo&gt;. A uprawnienie to push

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` |  |


### x cb repo collaborator edit

Edytuj rolę współpracownika repozytorium


- **Użycie**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


### x cb repo collaborator rm

Usuń współpracownika z repozytorium


- **Użycie**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` |  |


### x cb repo branch

Zarządzanie gałęziami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | Interaktywny interfejs do wyświetlania gałęzi repozytorium |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | Tabela terminala pokazuje gałęzie repozytorium |
| [x cb repo branch info](#x-cb-repo-branch-info) | Pokaż szczegółowe informacje o gałęzi |
| [x cb repo branch create](#x-cb-repo-branch-create) | Utwórz gałąź repozytorium |
| [x cb repo branch default](#x-cb-repo-branch-default) | Ustaw domyślną gałąź repozytorium |


### x cb repo branch ls

Interaktywny interfejs do wyświetlania gałęzi repozytorium


- **Przykłady**:

Za pomocą interaktywnego interfejsu wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

Tabela terminala pokazuje gałęzie repozytorium


- **Przykłady**:

Za pomocą tabeli terminala wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x cb repo branch ll
```

### x cb repo branch info

Pokaż szczegółowe informacje o gałęzi


- **Przykłady**:

Wypisz szczegóły gałęzi main w repozytorium x-cmd/x-cmd

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **Użycie**:

```sh
x cb repo branch info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x cb repo branch create

Utwórz gałąź repozytorium


- **Użycie**:

```sh
x cb repo branch create
```

### x cb repo branch default

Ustaw domyślną gałąź repozytorium


- **Użycie**:

```sh
x cb repo branch default <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x cb repo pr

Zarządzanie pull requestami repozytorium


- **Przykłady**:

Wypisz pull requesty w stanie otwartym

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Utworzono pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | Lista pull requestów |
| [x cb repo pr create](#x-cb-repo-pr-create) | Utwórz pull request |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | Edytuj pull request |
| [x cb repo pr info](#x-cb-repo-pr-info) | Pokaż informacje o pull request |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | Scalaj pull request |
| [x cb repo pr view](#x-cb-repo-pr-view) | Otwórz pull request w przeglądarce |


### x cb repo pr ls

Lista pull requestów


- **Przykłady**:

Lista pull requestów o stanie otwartym

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Użycie**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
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


### x cb repo pr create

Utwórz pull request


- **Przykłady**:

Utworzono pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Użycie**:

```sh
x cb repo pr create [FLAGS]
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


### x cb repo pr edit

Edytuj pull request


- **Użycie**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr info

Pokaż informacje o pull request


- **Użycie**:

```sh
x cb repo pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x cb repo pr merge

Scalaj pull request


- **Przykłady**:

Scalaj merge typu squash pull request &lt;pr_number&gt; w &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Użycie**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr view

Otwórz pull request w przeglądarce


- **Użycie**:

```sh
x cb repo pr view <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x cb repo hook

Zarządzanie webhookami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | Wypisz webhooki repozytorium |
| [x cb repo hook create](#x-cb-repo-hook-create) | Utwórz webhook repozytorium |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | Edytuj konfigurację webhooka repozytorium |
| [x cb repo hook info](#x-cb-repo-hook-info) | Pokaż szczegółowe informacje o webhooku repozytorium |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | Usuń webhook repozytorium |


### x cb repo hook ls

Wypisz webhooki repozytorium


- **Użycie**:

```sh
x cb repo hook ls
```

### x cb repo hook create

Utwórz webhook repozytorium


- **Użycie**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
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


### x cb repo hook edit

Edytuj konfigurację webhooka repozytorium


- **Użycie**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo hook info

Pokaż szczegółowe informacje o webhooku repozytorium


- **Użycie**:

```sh
x cb repo hook info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator webhooków |


### x cb repo hook rm

Usuń webhook repozytorium


- **Użycie**:

```sh
x cb repo hook rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator webhooków |


### x cb repo release

Zarządzanie wydaniami repozytorium


- **Przykłady**:

Wypisz wszystkie wydane wersje x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

Utwórz wydanie dla tagu v0.0.1 w repozytorium x-cmd/x-cmd

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Prześlij plik &lt;file_path&gt; jako załącznik wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | Lista wydań repozytorium |
| [x cb repo release create](#x-cb-repo-release-create) | Utwórz wydanie repozytorium |
| [x cb repo release rm](#x-cb-repo-release-rm) | Usuń wydanie repozytorium |
| [x cb repo release edit](#x-cb-repo-release-edit) | Zaktualizuj informacje o wydaniu |
| [x cb repo release info](#x-cb-repo-release-info) | Pokaż szczegółowe informacje o repozytorium |
| [x cb repo release latest](#x-cb-repo-release-latest) | Pokaż najnowsze wydanie |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | Zarządzanie załącznikami wydań repozytorium |


### x cb repo release ls

Lista wydań repozytorium


- **Przykłady**:

Lista wszystkich wydanych wersji x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x cb repo release ls
```

### x cb repo release create

Utwórz wydanie repozytorium


- **Przykłady**:

Utwórz wydanie dla tagu v0.0.1

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Utwórz w gałęzi main repozytorium x-cmd/x-cmd wydanie o nazwie v1.1.0 i opisie '# v1.1.0'

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Użycie**:

```sh
x cb repo release create [FLAGS]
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


### x cb repo release rm

Usuń wydanie repozytorium


- **Przykłady**:

Usuń wydanie o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x cb repo release rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |


### x cb repo release edit

Zaktualizuj informacje o wydaniu


- **Przykłady**:

Edytuj wydanie o ID &lt;release_id&gt; jako wersję przedpremierową

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Użycie**:

```sh
x cb repo release edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator wydania |


### x cb repo release info

Pokaż szczegółowe informacje o repozytorium


- **Przykłady**:

Pokaż informacje o wydaniu o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x cb repo release info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |


### x cb repo release latest

Pokaż najnowsze wydanie


- **Przykłady**:

Pokaż najnowsze wydanie x-cmd/x-cmd

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x cb repo release latest
```

### x cb repo release attachment

Zarządzanie załącznikami wydań repozytorium


- **Przykłady**:

Lista wszystkich zasobów załączników w wydaniu o ID &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Prześlij plik &lt;file_path&gt; jako załączniki wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Pobierz wszystkie załączniki z wydania o ID &lt;release_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | Lista załączników wydań repozytorium |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | Pobierz informacje o załączniku wydania repozytorium |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | Prześlij załącznik wydania repozytorium |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | Edytuj informacje o załączniku wydania repozytorium |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | Usuń załącznik wydania repozytorium |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | Pobierz wskazane zasoby załączników repozytorium |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | Pobierz wszystkie zasoby załączników wskazanego wydania |


### x cb repo release attachment ls

Lista załączników wydań repozytorium


- **Przykłady**:

Lista wszystkich zasobów załączników w wydaniu o ID &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Użycie**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

Pobierz informacje o załączniku wydania repozytorium


- **Przykłady**:

Pokaż informacje o zasobie załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Użycie**:

```sh
x cb repo release attachment|asset info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x cb repo release attachment upload

Prześlij załącznik wydania repozytorium


- **Przykłady**:

Prześlij plik &lt;file_path&gt; jako załączniki wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Użycie**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do przesyłanego pliku załącznika, stdin '-' |


### x cb repo release attachment edit

Edytuj informacje o załączniku wydania repozytorium


- **Przykłady**:

Zmień nazwy załączników w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **Użycie**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x cb repo release attachment rm

Usuń załącznik wydania repozytorium


- **Przykłady**:

Usuń zasób załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Użycie**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x cb repo release attachment download

Pobierz wskazane zasoby załączników repozytorium


- **Przykłady**:

Pobierz zasób załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **Użycie**:

```sh
x cb repo release attachment|asset download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x cb repo release attachment downloadall

Pobierz wszystkie zasoby załączników wskazanego wydania


- **Przykłady**:

Pobierz wszystkie załączniki z wydania o ID &lt;release_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Użycie**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |
