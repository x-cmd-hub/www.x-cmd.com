---
url: /pl/mod/gh/repo-release.md
---
# x gh repo release

zarządzanie wydaniami repozytorium

## Przykłady

Wypisz wszystkie wydania repozytorium x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

Utwórz wydanie dla tagu v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Prześlij plik &lt;file_path&gt; jako załącznik wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | Lista wydań repozytorium |
| [x gh repo release create](#x-gh-repo-release-create) | Utwórz wydanie repozytorium |
| [x gh repo release edit](#x-gh-repo-release-edit) | Zaktualizuj informacje o wydaniu |
| [x gh repo release info](#x-gh-repo-release-info) | Pokaż szczegółowe informacje o wydaniu |
| [x gh repo release latest](#x-gh-repo-release-latest) | Pokaż najnowsze wydanie |
| [x gh repo release rm](#x-gh-repo-release-rm) | Usuń wydanie repozytorium |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | Zarządzanie załącznikami wydania |


### x gh repo release ls

Lista wydań repozytorium


- **Przykłady**:

Wypisz wszystkie wydane wersje repozytorium x-cmd/x-cmd

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh repo release ls
```

### x gh repo release create

Utwórz wydanie repozytorium


- **Przykłady**:

Utwórz wydanie dla tagu v0.0.1

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Utwórz wydanie o nazwie v1.1.0 i opisie '# v1.1.0' w gałęzi main repozytorium x-cmd/x-cmd

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Użycie**:

```sh
x gh repo release create
```

### x gh repo release edit

Zaktualizuj informacje o wydaniu


- **Przykłady**:

Edytuj wydanie o ID &lt;release_id&gt; jako wersję wstępną

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Użycie**:

```sh
x gh repo release edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania (uzyskaj przez `x gh repo release ls`) |


### x gh repo release info

Pokaż szczegółowe informacje o wydaniu


- **Przykłady**:

Pokaż informacje o wydaniu o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x gh repo release info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania (uzyskaj za pomocą `x gh repo release ls`) |


### x gh repo release latest

Pokaż najnowsze wydanie


- **Przykłady**:

Pokaż najnowsze wydanie x-cmd/x-cmd

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh repo release latest
```

### x gh repo release rm

Usuń wydanie repozytorium


- **Przykłady**:

Usuń wydanie o ID &lt;release_id&gt; w repozytorium x-cmd/x-cmd

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Użycie**:

```sh
x gh repo release rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania (uzyskaj za pomocą `x gh repo release ls`) |


### x gh repo release attachment

Zarządzanie załącznikami wydania


- **Przykłady**:

Wypisz wszystkie zasoby załączników wydania o ID &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

Prześlij plik &lt;file_path&gt; jako załącznik wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

Pobierz wszystkie załączniki z wydania o ID &lt;release_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | Lista załączników wydania |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | Pobierz informacje o załączniku wydania |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | Prześlij załącznik wydania |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | Edytuj informacje o załączniku wydania |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | Usuń załącznik wydania |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | Pobierz wskazane załączniki wydania |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | Pobierz wszystkie załączniki wskazanego wydania |


### x gh repo release attachment ls

Lista załączników wydania


- **Przykłady**:

Wypisz wszystkie zasoby załączników wydania o ID &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Użycie**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

Pobierz informacje o załączniku wydania


- **Przykłady**:

Pokaż informacje o załączniku o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Użycie**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator załącznika (uzyskaj za pomocą `x gh repo release attachment ls`) |


### x gh repo release attachment upload

Prześlij załącznik wydania


- **Przykłady**:

Prześlij plik &lt;file_path&gt; jako załącznik wydania &lt;releaese_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Użycie**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka do przesyłanego pliku załącznika, stdin '-' |


### x gh repo release attachment edit

Edytuj informacje o załączniku wydania


- **Przykłady**:

Zmień nazwy załączników w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Użycie**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID załącznika (uzyskaj przez `x gh repo release attachment ls`) |


### x gh repo release attachment rm

Usuń załącznik wydania


- **Przykłady**:

Usuń zasób załącznika o ID &lt;attachment_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Użycie**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator załącznika (uzyskaj za pomocą `x gh repo release attachment ls`) |


### x gh repo release attachment download

Pobierz wskazane załączniki wydania


- **Przykłady**:

Pobierz zasób załącznika o ID &lt;attachment_id&gt; z repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Użycie**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator załącznika (uzyskaj za pomocą `x gh repo release attachment ls`) |


### x gh repo release attachment downloadall

Pobierz wszystkie załączniki wskazanego wydania


- **Przykłady**:

Pobierz wszystkie załączniki z wydania o ID &lt;release_id&gt; w repozytorium &lt;owner/repo&gt;

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Użycie**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator wydania |
