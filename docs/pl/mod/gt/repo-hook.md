---
url: /pl/mod/gt/repo-hook.md
---
# x gt repo hook

zarządzanie webhookami repozytorium

## Przykłady

Skonfiguruj domyślne webhooki push repozytorium &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Skonfiguruj tylko webhooki issue repozytorium &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | Wypisz webhooki repozytorium |
| [x gt repo hook create](#x-gt-repo-hook-create) | Utwórz webhook repozytorium |
| [x gt repo hook info](#x-gt-repo-hook-info) | Pokaż szczegółowe informacje o webhooku repozytorium |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | Edytuj konfigurację webhooku repozytorium |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | Usuń webhook repozytorium |
| [x gt repo hook test](#x-gt-repo-hook-test) | Przetestuj połączenie z adresem URL webhooku repozytorium |


### x gt repo hook ls

Wypisz webhooki repozytorium


- **Użycie**:

```sh
x gt repo hook ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x gt repo hook create

Utwórz webhook repozytorium


- **Przykłady**:

Skonfiguruj domyślne webhooki push repozytorium &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Skonfiguruj tylko webhooki issue repozytorium &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **Użycie**:

```sh
x gt repo hook create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--url` &lt;url&gt; | zdalny adres HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | typ szyfrowania |
| `--password` &lt;password&gt; | Żądaj adresu URL z hasłem, aby zapobiec złośliwym żądaniom |
| `--no_push_events` | Wyłącz zdarzenie push kodu (domyślnie zdarzenie push kodu) |
| `--tag_push_events` | Włącz zdarzenie push tagu |
| `--issues_events` | Włącz zdarzenie tworzenia/zamykania issue |
| `--note_events` | Włącz zdarzenie komentarza do kodu/issue |
| `--merge_requests_events` | Włącz zdarzenie merge request/scalenia |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo hook info

Pokaż szczegółowe informacje o webhooku repozytorium


- **Użycie**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gt repo hook ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo hook edit

Edytuj konfigurację webhooku repozytorium


- **Użycie**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gt repo hook ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--url` &lt;url&gt; | zdalny adres HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | typ szyfrowania |
| `--password` &lt;password&gt; | Żądaj adresu URL z hasłem, aby zapobiec złośliwym żądaniom |
| `--no_push_events` | Wyłącz zdarzenie push kodu (domyślnie zdarzenie push kodu) |
| `--tag_push_events` | Włącz zdarzenie push tagu |
| `--issues_events` | Włącz zdarzenie tworzenia/zamykania issue |
| `--note_events` | Włącz zdarzenie komentarza do kodu/issue |
| `--merge_requests_events` | Włącz zdarzenie merge request/scalenia |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo hook rm

Usuń webhook repozytorium


- **Użycie**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gt repo hook ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--yes`, `-y` | Zignoruj potwierdzenie usunięcia |


### x gt repo hook test

Przetestuj połączenie z adresem URL webhooku repozytorium


- **Użycie**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID webhooka (uzyskaj przez `x gt repo hook ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
