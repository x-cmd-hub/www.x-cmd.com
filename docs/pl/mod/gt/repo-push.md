---
url: /pl/mod/gt/repo-push.md
---
# x gt repo push

zarządzanie regułami push repozytorium

## Przykłady

Skonfiguruj i włącz regułę push, która dopuszcza tylko sufiks adresu e-mail '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | Skonfiguruj regułę push repozytorium |
| [x gt repo push info](#x-gt-repo-push-info) | Pobierz informacje o regule push repozytorium |


### x gt repo push set

Skonfiguruj regułę push repozytorium


- **Przykłady**:

Skonfiguruj i włącz regułę push, która dopuszcza tylko sufiks adresu e-mail '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **Użycie**:

```sh
x gt repo push set [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | Ustaw sufiks adresu e-mail dla push |
| `--commit_message_regex` &lt;regex&gt; | Ustaw wyrażenie regularne komunikatu commitu |
| `--max_file_size` &lt;size&gt; | Ogranicz rozmiar pojedynczego pliku (MB, &lt;=100MB) |
| `--restrict_push_own_commit` | Wysyłaj tylko własne commity adresem właściciela |
| `--restrict_author_email_suffix` | Włącz push tylko z określonym sufiksem adresu e-mail |
| `--restrict_commit_message` | Włącz sprawdzanie wyrażenia regularnego komunikatu commitu |
| `--restrict_file_size` | Włącz sprawdzanie rozmiaru pojedynczego pliku |
| `--except_manager` | Włącz, aby administratorzy repozytorium ignorowali wszystkie kontrole |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo push info

Pobierz informacje o regule push repozytorium


- **Użycie**:

```sh
x gt repo push info [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |
