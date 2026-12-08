---
url: /pl/mod/gl/repo-hook.md
---
# x gl repo hook

Zarządzanie hookami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | Wypisz hooki repozytorium |
| [x gl repo hook info](#x-gl-repo-hook-info) | Wyświetl informacje o hookach repozytorium |
| [x gl repo hook create](#x-gl-repo-hook-create) | Utwórz hook repozytorium |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | Edytuj hook repozytorium |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | Usuń hook repozytorium |


### x gl repo hook ls

Wypisz hooki repozytorium


- **Użycie**:

```sh
x gl repo hook ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo hook info

Wyświetl informacje o hookach repozytorium


- **Przykłady**:

Pobierz informacje o hooku o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **Użycie**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Unikalny identyfikator hooka |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo hook create

Utwórz hook repozytorium


- **Przykłady**:

Dodaj hook z url &lt;url&gt; dla repozytorium &lt;owner/repo&gt;

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **Użycie**:

```sh
x gl repo hook create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--url` | Adres URL hooka |
| `--token` | Tajny token do walidacji otrzymanych ładunków |
| `--push_events_branch_filter` | Wyzwól hook przy zdarzeniach push tylko dla pasujących gałęzi |
| `--issues_events` | Wyzwól hook przy zdarzeniach zgłoszeń |
| `--job_events` | Wyzwól hook przy zdarzeniach zadań |
| `--note_events` | Wyzwól hook przy zdarzeniach notatek |
| `--push_events` | Wyzwól hook przy zdarzeniach push |
| `--pipeline_events` | Wyzwól hook przy zdarzeniach potoków |
| `--tag_push_events` | Wyzwól hook przy zdarzeniach push tagów |
| `--wiki_page_events` | Wyzwól hook przy zdarzeniach wiki |
| `--deployment_events` | Wyzwól hook przy zdarzeniach wiki |
| `--merge_requests_events` | Wyzwól hook przy zdarzeniach wiki |
| `--enable_ssl_verification` | Weryfikuj SSL przy wywołaniu hooka |
| `--confidential_note_events` | Wyzwól hook przy zdarzeniach poufnych notatek |
| `--confidential_issues_events` | Wyzwól hook przy zdarzeniach poufnych zgłoszeń |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo hook edit

Edytuj hook repozytorium


- **Przykłady**:

Edytuj url hooka o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **Użycie**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Unikalny identyfikator hooka |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--url` | Adres URL hooka |
| `--token` | Tajny token do walidacji otrzymanych ładunków |
| `--push_events_branch_filter` | Wyzwól hook przy zdarzeniach push tylko dla pasujących gałęzi |
| `--issues_events` | Wyzwól hook przy zdarzeniach zgłoszeń |
| `--job_events` | Wyzwól hook przy zdarzeniach zadań |
| `--note_events` | Wyzwól hook przy zdarzeniach notatek |
| `--push_events` | Wyzwól hook przy zdarzeniach push |
| `--pipeline_events` | Wyzwól hook przy zdarzeniach potoków |
| `--releases_events` | Wyzwól hook przy zdarzeniach wydania |
| `--tag_push_events` | Wyzwól hook przy zdarzeniach push tagów |
| `--wiki_events` | Wyzwól hook przy zdarzeniach wiki |
| `--deployment_events` | Wyzwól hook przy zdarzeniach wiki |
| `--merge_requests_events` | Wyzwól hook przy zdarzeniach wiki |
| `--enable_ssl_verification` | Weryfikuj SSL przy wywołaniu hooka |
| `--confidential_note_events` | Wyzwól hook przy zdarzeniach poufnych notatek |
| `--confidential_issues_events` | Wyzwól hook przy zdarzeniach poufnych zgłoszeń |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo hook rm

Usuń hook repozytorium


- **Przykłady**:

Usuń żądanie scalenia o id 16533 w repozytorium &lt;owner/repo&gt;

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **Użycie**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Unikalny identyfikator hooka |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |
