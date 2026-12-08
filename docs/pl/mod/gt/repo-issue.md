---
url: /pl/mod/gt/repo-issue.md
---
# x gt repo issue

zarządzanie issue repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | Wypisz issue repozytorium |
| [x gt repo issue info](#x-gt-repo-issue-info) | Pobierz szczegóły issue repozytorium |
| [x gt repo issue log](#x-gt-repo-issue-log) | Wypisz dzienniki issue repozytorium |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | zarządzanie komentarzami do issue |


### x gt repo issue ls

Wypisz issue repozytorium


- **Użycie**:

```sh
x gt repo issue ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--direction` &lt;desc,asc&gt; | kierunek sortowania |
| `--sort` &lt;created,updated&gt; | sposób sortowania |
| `--state` &lt;all,...&gt; | stan issue |
| `--labels` &lt;labels(separator ,)&gt; | filtruj według etykiet |
| `--assignee` &lt;username&gt; | osoba przypisana |
| `--creator` &lt;username&gt; | twórca |
| `--program` &lt;project_name&gt; | nazwa projektu |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo issue info

Pobierz szczegóły issue repozytorium


- **Użycie**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (z rozróżnieniem wielkości liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo issue log

Wypisz dzienniki issue repozytorium


- **Użycie**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (z rozróżnieniem wielkości liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--sort` &lt;desc,asc&gt; | kierunek sortowania |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo issue comment

zarządzanie komentarzami do issue


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | Wypisz wszystkie komentarze |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | Utwórz komentarz |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | Edytuj komentarz |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | Usuń komentarz |


### x gt repo issue comment ls

Wypisz wszystkie komentarze


- **Użycie**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (z rozróżnieniem wielkości liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--since` &lt;ISO 8601&gt; | data od |
| `--order` &lt;asc,desc&gt; | kierunek sortowania |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo issue comment create

Utwórz komentarz


- **Użycie**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (z rozróżnieniem wielkości liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--body` &lt;body&gt; | Treść komentarza |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo issue comment edit

Edytuj komentarz


- **Użycie**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (z rozróżnieniem wielkości liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--body` &lt;body&gt; | Treść komentarza |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo issue comment rm

Usuń komentarz


- **Użycie**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (z rozróżnieniem wielkości liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
