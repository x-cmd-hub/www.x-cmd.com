---
url: /pl/mod/gt/repo-commit.md
---
# x gt repo commit

zarządzanie commitami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | Wypisz wszystkie informacje o commitach repozytorium |
| [x gt repo commit info](#x-gt-repo-commit-info) | Pokaż szczegółowe informacje o commicie |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | Pokaż różnicę między commitami |


### x gt repo commit ls

Wypisz wszystkie informacje o commitach repozytorium


- **Użycie**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | SHA commita bazowego lub nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `-p`, `--path` &lt;filer_path&gt; | filtruj według ścieżki pliku repozytorium |
| `--author` &lt;user&#124;email&gt; | filtruj według adresu e-mail lub nazwy użytkownika |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo commit info

Pokaż szczegółowe informacje o commicie


- **Użycie**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | SHA commita bazowego lub nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo commit diff

Pokaż różnicę między commitami


- **Użycie**:

```sh
x gt repo commit diff [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | SHA commita bazowego lub nazwa gałęzi |
| `--head` &lt;branch&#124;commit SHA&gt; | SHA commita docelowego lub nazwa gałęzi |
