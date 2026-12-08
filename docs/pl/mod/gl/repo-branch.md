---
url: /pl/mod/gl/repo-branch.md
---
# x gl repo branch

Zarządzanie gałęziami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | Wypisz gałęzie repozytorium |
| [x gl repo branch info](#x-gl-repo-branch-info) | Pobierz informacje o gałęzi repozytorium |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | Usuń gałąź repozytorium |
| [x gl repo branch default](#x-gl-repo-branch-default) | Ustaw domyślną gałąź |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | Zarządzanie chronionymi gałęziami |


### x gl repo branch ls

Wypisz gałęzie repozytorium


- **Użycie**:

```sh
x gl repo branch ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | Zwróć listę gałęzi zawierających szukany ciąg |
| `--page` | strona docelowa |
| `--per_page` | liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo branch info

Pobierz informacje o gałęzi repozytorium


- **Użycie**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo branch rm

Usuń gałąź repozytorium


- **Użycie**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--merged` | Usuń wszystkie gałęzie scalone z domyślną gałęzią repozytorium |


### x gl repo branch default

Ustaw domyślną gałąź


- **Użycie**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo branch protection

Zarządzanie chronionymi gałęziami


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | Informacje o chronionej gałęzi |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | Lista chronionych gałęzi |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | Usuń ochronę gałęzi |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | Ustaw gałąź jako chronioną gałąź |


### x gl repo branch protection info

Informacje o chronionej gałęzi


- **Użycie**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo branch protection ls

Lista chronionych gałęzi


- **Użycie**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--search` | Nazwa lub część nazwy chronionych gałęzi, których należy szukać |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo branch protection unset

Usuń ochronę gałęzi


- **Użycie**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |


### x gl repo branch protection set

Ustaw gałąź jako chronioną gałąź


- **Użycie**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--push_access_level` | Poziomy dostępu dozwolone dla push (domyślnie: 40) |
| `--merge_access_level` | Poziomy dostępu dozwolone dla scalania (domyślnie: 40) |
| `--unprotect_access_level` | Poziomy dostępu dozwolone do znoszenia ochrony (domyślnie: 40) |
| `--allow_force_push` | Zezwól wszystkim użytkownikom z dostępem push na wykonanie force push |
| `--json`, `-j` | Wyświetl surowe dane JSON |
