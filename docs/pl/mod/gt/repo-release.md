---
url: /pl/mod/gt/repo-release.md
---
# x gt repo release

zarządzanie wydaniami repozytorium

## Przykłady

Wypisz wszystkie wydania repozytorium x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

Utwórz w x-cmd/x-cmd wydanie v1.1.0 z opisem „# v1.1.0” w gałęzi main

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

Prześlij plik jako załącznik do wydania repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Wypisz wszystkie załączniki wydania repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | Wypisz wydania repozytorium |
| [x gt repo release create](#x-gt-repo-release-create) | Utwórz wydanie repozytorium |
| [x gt repo release info](#x-gt-repo-release-info) | Pokaż szczegółowe informacje o repozytorium |
| [x gt repo release edit](#x-gt-repo-release-edit) | Zaktualizuj informacje o wydaniu |
| [x gt repo release rm](#x-gt-repo-release-rm) | Usuń wydanie repozytorium |
| [x gt repo release latest](#x-gt-repo-release-latest) | Pokaż najnowsze wydanie |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | Zarządzanie załącznikami wydań repozytorium |


### x gt repo release ls

Wypisz wydania repozytorium


- **Przykłady**:

Wypisz wszystkie wydane wersje repozytorium x-cmd/x-cmd

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x gt repo release ls
```

### x gt repo release create

Utwórz wydanie repozytorium


- **Przykłady**:

Utwórz wydanie o nazwie v1.1.0 i opisie '# v1.1.0' w gałęzi main repozytorium x-cmd/x-cmd

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Użycie**:

```sh
x gt repo release create
```

### x gt repo release info

Pokaż szczegółowe informacje o repozytorium


- **Przykłady**:

Pokaż informacje o wydaniu o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x gt repo release info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania (uzyskaj przez `x gt repo release ls`) |


### x gt repo release edit

Zaktualizuj informacje o wydaniu


- **Przykłady**:

Edytuj wydanie o ID &lt;release_id&gt; jako wersję wstępną

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Użycie**:

```sh
x gt repo release edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania (uzyskaj przez `x gt repo release ls`) |


### x gt repo release rm

Usuń wydanie repozytorium


- **Przykłady**:

Usuń wydanie o ID &lt;release_id&gt; z repozytorium x-cmd/x-cmd

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x gt repo release rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania (uzyskaj przez `x gt repo release ls`) |


### x gt repo release latest

Pokaż najnowsze wydanie


- **Przykłady**:

Pokaż najnowsze wydanie x-cmd/x-cmd

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x gt repo release latest
```

### x gt repo release attachment

Zarządzanie załącznikami wydań repozytorium


- **Przykłady**:

Prześlij &lt;file_path&gt; jako załącznik do wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

Wypisz wszystkie załączniki wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Usuń załącznik &lt;attachment_id&gt; z wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | Wypisz załączniki wydań |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | Pobierz informacje o załączniku wydania |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | Prześlij plik jako załącznik wydania |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | Pobierz załącznik wydania |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | Usuń załącznik wydania |


### x gt repo release attachment ls

Wypisz załączniki wydań


- **Przykłady**:

Wypisz wszystkie załączniki wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

Wyjście listy załączników wydania &lt;release_id&gt; jako surowe dane JSON

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Użycie**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

Pobierz informacje o załączniku wydania


- **Przykłady**:

Pokaż informacje o załączniku &lt;attachment_id&gt; w wydaniu &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Użycie**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator załącznika wydania (uzyskaj przez `x gt repo release attachment ls`) |


### x gt repo release attachment upload

Prześlij plik jako załącznik wydania



::: tip
Odczytuje plik ze standardowego wejścia przez podanie `-` jako &lt;file_path&gt;. Nazwa załącznika domyślnie odpowiada nazwie pliku argumentu ścieżki.
:::


- **Przykłady**:

Prześlij &lt;file_path&gt; jako załącznik do wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Użycie**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku załącznika do przesłania. Użyj `-` aby czytać ze standardowego wejścia |


### x gt repo release attachment download

Pobierz załącznik wydania


- **Przykłady**:

Pobierz załącznik &lt;attachment_id&gt; z wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd do bieżącego katalogu

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

Pobierz załącznik &lt;attachment_id&gt; z wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd do katalogu ./dist

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Użycie**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator załącznika wydania (uzyskaj przez `x gt repo release attachment ls`) |


### x gt repo release attachment rm

Usuń załącznik wydania


- **Przykłady**:

Usuń załącznik &lt;attachment_id&gt; z wydania &lt;release_id&gt; repozytorium x-cmd/x-cmd

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Użycie**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator załącznika wydania (uzyskaj przez `x gt repo release attachment ls`) |
