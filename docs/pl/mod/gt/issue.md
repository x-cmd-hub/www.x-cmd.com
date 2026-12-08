---
url: /pl/mod/gt/issue.md
---
# x gt issue

Zarządzanie zgłoszeniami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | Lista issues |
| [x gt issue info](#x-gt-issue-info) | Pobierz informacje o issue |
| [x gt issue create](#x-gt-issue-create) | Utwórz issue |
| [x gt issue edit](#x-gt-issue-edit) | Edytuj issue |


### x gt issue ls

Lista issues według właściciela



`x gt issue ls` to połączony wielokomendowy skrót dla wygodnego użycia
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

Jeśli potrzebujesz większej kontroli lub użycia w skryptach, użyj ich


- **Przykłady**:

Lista issues bieżącego użytkownika

```sh
x gt issue ls
```

Lista issues repozytorium &lt;owner/repo&gt;

```sh
x gt issue ls <owner/repo>
```

Lista issues przedsiębiorstwa &lt;enterprise_address&gt;

```sh
x gt issue ls <enterprise_address>
```

- **Użycie**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka właściciela(enterprise&#124;owner/repo) [opcjonalnie: użyj bieżącego użytkownika] |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | Kierunek sortowania |
| `--state` &lt;open,progressing,closed,rejected&gt; | Stan issue |
| `--labels` &lt;label(separator ,)&gt; | Filtr etykiet |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt issue info

Pobierz informacje o issue



`x gt issue info` to połączony wielokomendowy skrót dla wygodnego użycia
* `x gt repo issue info`
* `x gt enterprise issue info`

Jeśli potrzebujesz większej kontroli lub użycia w skryptach, użyj ich


- **Przykłady**:

Pobierz informacje o issue &lt;issue_number&gt; z repozytorium &lt;owner&gt;/&lt;repo&gt;

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

Pobierz informacje o issue &lt;issue_number&gt; z repozytorium &lt;owner&gt;/&lt;repo&gt;

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

Pobierz informacje o issue &lt;issue_number&gt; z przedsiębiorstwa &lt;enterprise_address&gt;

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

Pobierz informacje o issue &lt;issue_number&gt; z przedsiębiorstwa &lt;enterprise_address&gt;

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **Użycie**:

```sh
x gt issue info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (uwzględnia wielkość liter, bez #) |


### x gt issue create

Utwórz issue


- **Użycie**:

```sh
x gt issue create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--owner` &lt;path&gt; | Podaj nazwę właściciela (enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | Tytuł issue |
| `--body` &lt;str&gt; | opis issue (obsługuje markdown) |
| `--type` &lt;issue_type&gt; | własny typ issue (domyślny typ przedsiębiorstwa to „Zadanie”) |
| `--assignee` &lt;user_login&gt; | osoba przypisana do issue |
| `--collaborators` &lt;user_login(separator ,)&gt; | współpracownicy issue |
| `--milestone` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;label(separator ,)&gt; | etykiety issue |
| `--program` &lt;id&gt; | ID projektu |
| `--security` | Oznacz issue jako prywatne |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt issue edit

Edytuj issue


- **Przykłady**:

Zmień stan issue &lt;issue_number&gt; przedsiębiorstwa &lt;enterprise_address&gt; na w toku

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **Użycie**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer issue (uwzględnia wielkość liter, bez #) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--owner` &lt;path&gt; | Podaj nazwę właściciela (enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | Stan issue |
| `--title` &lt;title&gt; | Tytuł issue |
| `--body` &lt;str&gt; | opis issue (obsługuje markdown) |
| `--type` &lt;issue_type&gt; | własny typ issue (domyślny typ przedsiębiorstwa to „Zadanie”) |
| `--assignee` &lt;user_login&gt; | osoba przypisana do issue |
| `--collaborators` &lt;user_login(separator ,)&gt; | współpracownicy issue |
| `--milestone` &lt;id&gt; | ID kamienia milowego |
| `--labels` &lt;label(separator ,)&gt; | etykiety issue |
| `--program` &lt;id&gt; | ID projektu |
| `--security` | Oznacz issue jako prywatne |
| `--json`, `-j` | Wyświetl surowe dane JSON |
