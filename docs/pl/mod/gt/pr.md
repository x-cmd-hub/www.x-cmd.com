---
url: /pl/mod/gt/pr.md
---
# x gt pr

Zarządzanie pull requestami

## Przykłady

Lista otwartych PR repozytorium &lt;owner/repo&gt;

```sh
x gt pr ls --repo <owner/repo>
```

Zaliczona recenzja i testy, scal PR &lt;pr_number&gt; w &lt;owner/repo&gt; metodą squash

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | Skonfiguruj recenzentów i testerów repozytorium |
| [x gt pr ls](#x-gt-pr-ls) | Lista pull requestów |
| [x gt pr create](#x-gt-pr-create) | Utwórz pull request |
| [x gt pr edit](#x-gt-pr-edit) | Edytuj pull request |
| [x gt pr info](#x-gt-pr-info) | Pokaż informacje o pull request |
| [x gt pr log](#x-gt-pr-log) | Lista dzienników pull request |
| [x gt pr commit](#x-gt-pr-commit) | Lista komunikatów commitów pull request |
| [x gt pr browse](#x-gt-pr-browse) | Otwórz pull request w przeglądarce |
| [x gt pr merge](#x-gt-pr-merge) | Scal pull request |
| [x gt pr assign](#x-gt-pr-assign) | Zarządzanie recenzentami pull request w repozytorium |
| [x gt pr tester](#x-gt-pr-tester) | Zarządzanie testerami pull request w repozytorium |


### x gt pr set

Skonfiguruj recenzentów i testerów repozytorium


- **Przykłady**:

Ustaw x-foo i x-bar jako recenzentów i testerów repozytorium &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Użycie**:

```sh
x gt pr set [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista nazw użytkowników recenzentów |
| `--testers` &lt;userlist(separator ,)&gt; | Lista nazw użytkowników testerów |
| `--assignees_number` &lt;num&gt; | Liczba recenzentów |
| `--testers_number` &lt;num&gt; | Liczba testerów |
| `--json`, `-j` | Wyjście surowych danych JSON |


### x gt pr ls

Lista pull requestów


- **Użycie**:

```sh
x gt pr ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | Stan PR |
| `--head` &lt;branch&gt; | Gałąź źródłowa |
| `--base` &lt;branch&gt; | Gałąź docelowa |
| `--since` &lt;ISO 8601&gt; | Od daty aktualizacji |
| `--sort` &lt;created,updated...&gt; | Sposób sortowania |
| `--direction` &lt;desc,asc&gt; | Kierunek sortowania |
| `--milestone_number` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;labels(separator ,)&gt; | Filtruj według etykiet |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyjście surowych danych JSON |
| `--csv` | Wyjście surowych danych CSV |
| `--yml` | Wyjście surowych danych YML |


### x gt pr create

Utwórz pull request


- **Użycie**:

```sh
x gt pr create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | Tytuł pull requestu |
| `--head` &lt;branch&gt; | Gałąź źródłowa |
| `--base` &lt;branch&gt; | Gałąź docelowa |
| `--body` &lt;content&gt; | Treść pull requestu |
| `--milestone_number` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;labels(separator ,)&gt; | Etykiety |
| `--issue` &lt;issue_id&gt; | ID powiązanego issue |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista nazw użytkowników recenzentów |
| `--testers` &lt;userlist(separator ,)&gt; | Lista nazw użytkowników testerów |
| `--assignees_number` &lt;num&gt; | Liczba recenzentów |
| `--testers_number` &lt;num&gt; | Liczba testerów |
| `--close_related_issue` | Zamknij powiązane issue po scaleniu |
| `--prune_source_branch` | Usuń gałąź źródłową po scaleniu |
| `--draft` | Oznacz PR jako szkic |
| `--squash` | Scal PR metodą squash |
| `--json`, `-j` | Wyjście surowych danych JSON |


### x gt pr edit

Edytuj pull request


- **Użycie**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | Stan pull requestu |
| `--title` &lt;title&gt; | Tytuł pull requestu |
| `--body` &lt;content&gt; | Treść pull requestu |
| `--milestone_number` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;labels(separator ,)&gt; | Etykiety |
| `--assignees_number` &lt;num&gt; | Liczba recenzentów |
| `--testers_number` &lt;num&gt; | Liczba testerów |
| `--draft` | Oznacz PR jako szkic |
| `--squash` | Scal PR metodą squash |
| `--json`, `-j` | Wyjście surowych danych JSON |


### x gt pr info

Pokaż informacje o pull request


- **Użycie**:

```sh
x gt pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr log

Lista dzienników pull request


- **Użycie**:

```sh
x gt pr log <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr commit

Lista komunikatów commitów pull request


- **Użycie**:

```sh
x gt pr commit <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr browse

Otwórz pull request w przeglądarce


- **Użycie**:

```sh
x gt pr browse|b <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr merge

Scal pull request


- **Użycie**:

```sh
x gt pr merge [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | Metoda scalania |
| `--title` &lt;merge_title&gt; | Tytuł scalenia |
| `--description` &lt;desc&gt; | Opis scalenia |
| `--prune_source_branch` | Usuń gałąź źródłową |
| `--json`, `-j` | Wyjście surowych danych JSON |


### x gt pr assign

Zarządzanie recenzentami pull request w repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | Dodaj recenzenta |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | Usuń recenzenta |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | Zresetuj recenzentów |
| [x gt pr assign review](#x-gt-pr-assign-review) | Obsługa akceptacji recenzenta |


### x gt pr assign add

Dodaj recenzenta


- **Użycie**:

```sh
x gt pr assign add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr assign rm

Usuń recenzenta


- **Użycie**:

```sh
x gt pr assign rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr assign reset

Zresetuj recenzentów


- **Użycie**:

```sh
x gt pr assign reset <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr assign review

Obsługa akceptacji recenzenta


- **Użycie**:

```sh
x gt pr assign review <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr tester

Zarządzanie testerami pull request w repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | Dodaj testera |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | Usuń testera |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | Zresetuj testerów |
| [x gt pr tester test](#x-gt-pr-tester-test) | Obsługa zaliczenia testów |


### x gt pr tester add

Dodaj testera


- **Użycie**:

```sh
x gt pr tester add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr tester rm

Usuń testera


- **Użycie**:

```sh
x gt pr tester rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr tester reset

Zresetuj testerów


- **Użycie**:

```sh
x gt pr tester reset <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |


### x gt pr tester test

Obsługa zaliczenia testów


- **Użycie**:

```sh
x gt pr tester test <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer PR |
