---
url: /pl/mod/gl/repo-member.md
---
# x gl repo member

Zarządzanie członkami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | Wypisz członków repozytorium |
| [x gl repo member info](#x-gl-repo-member-info) | Pokaż informacje o użytkowniku będącym członkiem repozytorium |
| [x gl repo member add](#x-gl-repo-member-add) | Dodaj członka repozytorium |
| [x gl repo member edit](#x-gl-repo-member-edit) | Zaktualizuj członka repozytorium |
| [x gl repo member rm](#x-gl-repo-member-rm) | Usuń członka repozytorium |


### x gl repo member ls

Wypisz członków repozytorium


- **Użycie**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--query` | Szukaj określonych użytkowników |
| `--skip_users` | Odfiltruj użytkowników o podanym identyfikatorze |
| `--show_seat_info` | Pokaż informacje o miejscach dla użytkowników |
| `--page` | strona docelowa |
| `--per_page` | liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo member info

Pokaż informacje o użytkowniku będącym członkiem repozytorium


- **Użycie**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo member add

Dodaj członka repozytorium


- **Przykłady**:

Dodaj użytkownika &lt;user_path&gt; jako dewelopera (poziom dostępu 30) do repozytorium &lt;owner/repo&gt;

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **Użycie**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |
| `#n` |  |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Prawidłowy poziom dostępu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--expires_at` | Ciąg daty w formacie YEAR-MONTH-DAY |
| `--invite_source` | Źródło zaproszenia rozpoczynającego proces tworzenia członka |
| `--tasks_to_be_done` | Zadania, na których zaproszony powinien się skupić |
| `--tasks_repo_id` | Identyfikator projektu, w którym mają zostać utworzone zgłoszenia zadań |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo member edit

Zaktualizuj członka repozytorium


- **Użycie**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | Prawidłowy poziom dostępu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--expires_at` | Ciąg daty w formacie YEAR-MONTH-DAY |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo member rm

Usuń członka repozytorium


- **Użycie**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;user_path&gt; lub .id=&lt;user_id&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--unassign_issuables` | Cofnij przypisanie przypisywalnych elementów |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |
