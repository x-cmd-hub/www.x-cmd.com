---
url: /pl/mod/gt/repo-pr.md
---
# x gt repo pr

zarządzanie pull requestami repozytorium

## Przykłady

Wypisz PR w stanie otwartym dla &lt;owner/repo&gt;

```sh
x gt repo pr ls --repo <owner/repo>
```

Przejdź przegląd, przejdź testy, scal squash PR &lt;pr_number&gt; w &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | Skonfiguruj recenzentów i testerów repozytorium |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | Wypisz pull requesty |
| [x gt repo pr create](#x-gt-repo-pr-create) | Utwórz pull request |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | Edytuj pull request |
| [x gt repo pr info](#x-gt-repo-pr-info) | Pokaż informacje o pull requestcie |
| [x gt repo pr log](#x-gt-repo-pr-log) | Wypisz dziennik pull requestu |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | Wypisz komunikaty commitów pull requestu |
| [x gt repo pr web](#x-gt-repo-pr-web) | Otwórz pull request w przeglądarce |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | Scal pull request |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | zarządzanie recenzentami pull requestów repozytorium |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | zarządzanie testerami pull requestów repozytorium |


### x gt repo pr set

Skonfiguruj recenzentów i testerów repozytorium


- **Przykłady**:

Ustaw x-foo i x-bar jako recenzentów i testerów repozytorium &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Użycie**:

```sh
x gt repo pr set [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista nazw użytkowników recenzentów |
| `--testers` &lt;userlist(separator ,)&gt; | lista nazw użytkowników testerów |
| `--assignees_number` &lt;num&gt; | liczba recenzentów |
| `--testers_number` &lt;num&gt; | liczba testerów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr ls

Wypisz pull requesty


- **Użycie**:

```sh
x gt repo pr ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--state` &lt;open,merged,closed,all&gt; | stan pull requesta |
| `--head` &lt;branch&gt; | gałąź źródłowa |
| `--base` &lt;branch&gt; | gałąź docelowa |
| `--since` &lt;ISO 8601&gt; | data aktualizacji od |
| `--sort` &lt;created,updated...&gt; | sposób sortowania |
| `--direction` &lt;desc,asc&gt; | kierunek sortowania |
| `--milestone_number` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;labels(separator ,)&gt; | filtruj według etykiet |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr create

Utwórz pull request


- **Użycie**:

```sh
x gt repo pr create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--title` &lt;title&gt; | tytuł pull requesta |
| `--head` &lt;branch&gt; | gałąź źródłowa |
| `--base` &lt;branch&gt; | gałąź docelowa |
| `--body` &lt;content&gt; | treść pull requesta |
| `--milestone_number` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;labels(separator ,)&gt; | etykiety |
| `--issue` &lt;issue_id&gt; | ID powiązanego issue |
| `--assignees` &lt;userlist(separator ,)&gt; | lista nazw użytkowników recenzentów |
| `--testers` &lt;userlist(separator ,)&gt; | lista nazw użytkowników testerów |
| `--assignees_number` &lt;num&gt; | liczba recenzentów |
| `--testers_number` &lt;num&gt; | liczba testerów |
| `--close_related_issue` | zamknij powiązane issue po scaleniu |
| `--prune_source_branch` | usuń gałąź źródłową po scaleniu |
| `--draft` | oznacz PR jako szkic |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr edit

Edytuj pull request


- **Użycie**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--state` &lt;open,closed&gt; | stan PR |
| `--title` &lt;title&gt; | tytuł pull requesta |
| `--body` &lt;content&gt; | treść pull requesta |
| `--milestone_number` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;labels(separator ,)&gt; | etykiety |
| `--assignees_number` &lt;num&gt; | liczba recenzentów |
| `--testers_number` &lt;num&gt; | liczba testerów |
| `--draft` | oznacz PR jako szkic |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr info

Pokaż informacje o pull requestcie


- **Użycie**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr log

Wypisz dziennik pull requestu


- **Użycie**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--sort` &lt;desc,asc...&gt; | sposób sortowania |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr commit

Wypisz komunikaty commitów pull requestu


- **Użycie**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x gt repo pr web

Otwórz pull request w przeglądarce


- **Użycie**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x gt repo pr merge

Scal pull request


- **Użycie**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | sposób scalania |
| `--title` &lt;merge_title&gt; | tytuł scalenia |
| `--description` &lt;desc&gt; | opis scalenia |
| `--prune_source_branch` | usuń gałąź źródłową |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr assign

zarządzanie recenzentami pull requestów repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | Dodaj recenzenta |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | Usuń recenzenta |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | Zresetuj recenzenta |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | Obsłuż zatwierdzenie recenzenta |


### x gt repo pr assign add

Dodaj recenzenta


- **Użycie**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista nazw użytkowników recenzentów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr assign rm

Usuń recenzenta


- **Użycie**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista nazw użytkowników recenzentów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr assign reset

Zresetuj recenzenta


- **Użycie**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--reset_all` | zresetuj wszystkich recenzentów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr assign review

Obsłuż zatwierdzenie recenzenta


- **Użycie**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--force` | wymuś |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr tester

zarządzanie testerami pull requestów repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | Dodaj testera |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | Usuń testera |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | Zresetuj testera |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | Obsłuż zatwierdzenie testów |


### x gt repo pr tester add

Dodaj testera


- **Użycie**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | lista nazw użytkowników testerów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr tester rm

Usuń testera


- **Użycie**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | lista nazw użytkowników testerów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr tester reset

Zresetuj testera


- **Użycie**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--reset_all` | zresetuj wszystkich testerów |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo pr tester test

Obsłuż zatwierdzenie testów


- **Użycie**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--force` | wymuś |
| `--json`, `-j` | wyjście surowych danych JSON |
