---
url: /pl/mod/tea/repo.md
---
# x tea repo

zarządzanie repozytoriami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | Interaktywny interfejs do wyświetlania repozytoriów według właściciela |
| [x tea repo ll](#x-tea-repo-ll) | Tabela terminala wyświetla repozytoria według właściciela |
| [x tea repo info](#x-tea-repo-info) | Pokaż informacje o repozytorium |
| [x tea repo cl](#x-tea-repo-cl) | Sklonuj repozytorium |
| [x tea repo create](#x-tea-repo-create) | Utwórz repozytorium |
| [x tea repo edit](#x-tea-repo-edit) | Edytuj konfigurację repozytorium |
| [x tea repo tag](#x-tea-repo-tag) | Wypisz listę tagów repozytorium |
| [x tea repo team](#x-tea-repo-team) | Wypisz listę zespołów repozytorium |
| [x tea repo rm](#x-tea-repo-rm) | Usuń repozytorium |
| [x tea repo collaborator](#x-tea-repo-collaborator) | Zarządzanie współpracownikami repozytorium |
| [x tea repo branch](#x-tea-repo-branch) | Zarządzanie gałęziami repozytorium |
| [x tea repo pr](#x-tea-repo-pr) | Zarządzanie pull request repozytorium |
| [x tea repo hook](#x-tea-repo-hook) | Zarządzanie webhookami repozytorium |
| [x tea repo release](#x-tea-repo-release) | Zarządzanie wydaniami repozytorium |


### x tea repo ls

Interaktywny interfejs do wyświetlania repozytoriów według właściciela



`x tea repo ls` to połączony składniowo zapis wielu poleceń dla wygodnego użycia
* `x tea user repo ls`
* `x tea org repo ls`



Jeśli potrzebujesz większej kontroli, użyj ich bezpośrednio


- **Przykłady**:

Wypisanie repozytoriów bieżącego użytkownika jako listy

```sh
x tea repo ls
```

Wypisz repozytoria organizacji przy użyciu interaktywnego interfejsu

```sh
x tea repo ls <org_path>
```

- **Użycie**:

```sh
x tea repo ls
```

### x tea repo ll

Tabela terminala wyświetla repozytoria według właściciela


- **Użycie**:

```sh
x tea repo ll
```

### x tea repo info

Pokaż informacje o repozytorium


- **Użycie**:

```sh
x tea repo info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x tea repo cl

Sklonuj repozytorium


- **Użycie**:

```sh
x tea repo cl|clone <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

Utwórz repozytorium



`x tea repo create` to połączony składniowo zapis wielu poleceń dla wygodnego użycia
* `x tea user repo create`
* `x tea org repo create`

Jeśli potrzebujesz większej kontroli lub użycia w skrypcie, użyj ich bezpośrednio


- **Przykłady**:

Utwórz publiczne repozytorium o nazwie x-cmd

```sh
x tea repo create --access public x-cmd
```

- **Użycie**:

```sh
x tea repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

Edytuj konfigurację repozytorium


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x tea repo edit --access private user/x-cmd
```

Zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Użycie**:

```sh
x tea repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x tea repo tag

Wypisz listę tagów repozytorium


- **Użycie**:

```sh
x tea repo tag
```

### x tea repo team

Wypisz listę zespołów repozytorium


- **Użycie**:

```sh
x tea repo team
```

### x tea repo rm

Usuń repozytorium


- **Użycie**:

```sh
x tea repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x tea repo collaborator

Zarządzanie współpracownikami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | Interaktywny interfejs wyświetlający współpracowników repozytorium |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | Tabela terminala wyświetla współpracowników repozytorium |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | Dodaj współpracownika do repozytorium |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | Edytuj rolę współpracownika repozytorium |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | Usuń współpracownika z repozytorium |


### x tea repo collaborator ls

Interaktywny interfejs wyświetlający współpracowników repozytorium


- **Przykłady**:

Wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt; przy użyciu interaktywnego interfejsu

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Użycie**:

```sh
x tea repo collaborator|c ls [FLAGS]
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


### x tea repo collaborator ll

Tabela terminala wyświetla współpracowników repozytorium


- **Przykłady**:

Wypisz współpracowników repozytorium &lt;owner&gt;/&lt;repo&gt; tabelą terminala

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Użycie**:

```sh
x tea repo collaborator|c ll [FLAGS]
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


### x tea repo collaborator add

Dodaj współpracownika do repozytorium


- **Przykłady**:

Dodaj współpracownika &lt;user&gt; do &lt;org&gt;/&lt;repo&gt;. A uprawnienie to push

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` |  |


### x tea repo collaborator edit

Edytuj rolę współpracownika repozytorium


- **Użycie**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


### x tea repo collaborator rm

Usuń współpracownika z repozytorium


- **Użycie**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` |  |


### x tea repo branch

Zarządzanie gałęziami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | Interaktywny interfejs wyświetlający gałęzie repozytorium |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | Tabela terminala wyświetla gałęzie repozytorium |
| [x tea repo branch info](#x-tea-repo-branch-info) | Pokaż szczegółowe informacje o gałęzi |
| [x tea repo branch create](#x-tea-repo-branch-create) | Utwórz gałąź repozytorium |
| [x tea repo branch default](#x-tea-repo-branch-default) | Ustaw domyślną gałąź repozytorium |


### x tea repo branch ls

Interaktywny interfejs wyświetlający gałęzie repozytorium


- **Przykłady**:

Za pomocą interaktywnego interfejsu wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

Tabela terminala wyświetla gałęzie repozytorium


- **Przykłady**:

Za pomocą tabeli terminala wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x tea repo branch ll
```

### x tea repo branch info

Pokaż szczegółowe informacje o gałęzi


- **Przykłady**:

Wypisz szczegóły gałęzi main w repozytorium x-cmd/x-cmd

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Użycie**:

```sh
x tea repo branch info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x tea repo branch create

Utwórz gałąź repozytorium


- **Użycie**:

```sh
x tea repo branch create
```

### x tea repo branch default

Ustaw domyślną gałąź repozytorium


- **Użycie**:

```sh
x tea repo branch default <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x tea repo pr

Zarządzanie pull request repozytorium


- **Przykłady**:

Wypisz pull requesty ze stanem otwartym

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

Tworzy pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | Lista pull requestów |
| [x tea repo pr create](#x-tea-repo-pr-create) | Utwórz pull request |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | Edytuj pull request |
| [x tea repo pr info](#x-tea-repo-pr-info) | Pokaż informacje o pull request |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | Scalaj pull request |
| [x tea repo pr view](#x-tea-repo-pr-view) | Otwórz pull request w przeglądarce |


### x tea repo pr ls

Lista pull requestów


- **Przykłady**:

Lista pull requestów o stanie otwartym

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Użycie**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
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


### x tea repo pr create

Utwórz pull request


- **Przykłady**:

Utworzono pull request w repozytorium x-cmd/x-cmd z tytułem "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Użycie**:

```sh
x tea repo pr create [FLAGS]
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


### x tea repo pr edit

Edytuj pull request


- **Użycie**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr info

Pokaż informacje o pull request


- **Użycie**:

```sh
x tea repo pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x tea repo pr merge

Scalaj pull request


- **Przykłady**:

Scalaj merge typu squash pull request &lt;pr_number&gt; w &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Użycie**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr view

Otwórz pull request w przeglądarce


- **Użycie**:

```sh
x tea repo pr view <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x tea repo hook

Zarządzanie webhookami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | Wypisuje webhooki repozytorium |
| [x tea repo hook create](#x-tea-repo-hook-create) | Tworzy webhook repozytorium |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | Edytuje konfigurację webhooka repozytorium |
| [x tea repo hook info](#x-tea-repo-hook-info) | Wyświetla szczegółowe informacje o webhooku repozytorium |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | Usuwa webhook repozytorium |


### x tea repo hook ls

Wypisuje webhooki repozytorium


- **Użycie**:

```sh
x tea repo hook ls
```

### x tea repo hook create

Tworzy webhook repozytorium


- **Użycie**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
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


### x tea repo hook edit

Edytuje konfigurację webhooka repozytorium


- **Użycie**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo hook info

Wyświetla szczegółowe informacje o webhooku repozytorium


- **Użycie**:

```sh
x tea repo hook info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator webhooków |


### x tea repo hook rm

Usuwa webhook repozytorium


- **Użycie**:

```sh
x tea repo hook rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator webhooków |


### x tea repo release

Zarządzanie wydaniami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | Wymień wydania repozytorium |
| [x tea repo release create](#x-tea-repo-release-create) | Utwórz wydanie repozytorium |
| [x tea repo release rm](#x-tea-repo-release-rm) | Usuń wydanie repozytorium |
| [x tea repo release edit](#x-tea-repo-release-edit) | Zaktualizuj informacje o wydaniu |
| [x tea repo release info](#x-tea-repo-release-info) | Pokaż szczegółowe informacje o repozytorium |
| [x tea repo release latest](#x-tea-repo-release-latest) | Pokaż najnowsze wydanie |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | Zarządzanie załącznikami wydań repozytorium |


### x tea repo release ls

Wymień wydania repozytorium


- **Przykłady**:

Wymień wszystkie wydane wersje x-cmd

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x tea repo release ls
```

### x tea repo release create

Utwórz wydanie repozytorium


- **Użycie**:

```sh
x tea repo release create [FLAGS]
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


### x tea repo release rm

Usuń wydanie repozytorium


- **Użycie**:

```sh
x tea repo release rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |


### x tea repo release edit

Zaktualizuj informacje o wydaniu


- **Użycie**:

```sh
x tea repo release edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator wydania |


### x tea repo release info

Pokaż szczegółowe informacje o repozytorium


- **Użycie**:

```sh
x tea repo release info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |


### x tea repo release latest

Pokaż najnowsze wydanie


- **Użycie**:

```sh
x tea repo release latest
```

### x tea repo release attachment

Zarządzanie załącznikami wydań repozytorium


- **Przykłady**:

Wymień załączniki wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Prześlij plik &lt;file_path&gt; jako załącznik wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | Wymień załączniki wydań repozytorium |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | Pobierz informacje o załączniku wydania repozytorium |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | Prześlij załącznik wydania repozytorium |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | Edytuj informacje o załącznikach wydań repozytorium |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | Usuń załącznik wydania repozytorium |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | Pobierz wskazane zasoby załączników repozytorium |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | Pobierz wszystkie zasoby załączników wskazanego wydania |


### x tea repo release attachment ls

Wymień załączniki wydań repozytorium


- **Użycie**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

Pobierz informacje o załączniku wydania repozytorium


- **Użycie**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x tea repo release attachment upload

Prześlij załącznik wydania repozytorium


- **Użycie**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do przesyłanego pliku załącznika, stdin '-' |


### x tea repo release attachment edit

Edytuj informacje o załącznikach wydań repozytorium


- **Użycie**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x tea repo release attachment rm

Usuń załącznik wydania repozytorium


- **Użycie**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x tea repo release attachment download

Pobierz wskazane zasoby załączników repozytorium


- **Użycie**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika |


### x tea repo release attachment downloadall

Pobierz wszystkie zasoby załączników wskazanego wydania


- **Użycie**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |
