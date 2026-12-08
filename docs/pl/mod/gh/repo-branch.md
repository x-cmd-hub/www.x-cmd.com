---
url: /pl/mod/gh/repo-branch.md
---
# x gh repo branch

zarządzanie gałęziami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | Interaktywny UI pokazuje gałęzie repozytorium |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | wypisz listę gałęzi repozytorium |
| [x gh repo branch info](#x-gh-repo-branch-info) | pokaż szczegóły gałęzi |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | pokaż informacje o referencji gałęzi |
| [x gh repo branch create](#x-gh-repo-branch-create) | utwórz gałąź repozytorium |
| [x gh repo branch default](#x-gh-repo-branch-default) | ustaw domyślną gałąź repozytorium |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | zmień nazwę gałęzi repozytorium |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | usuń gałąź repozytorium |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | zarządzanie chronionymi gałęziami repozytorium |


### x gh repo branch ls

Interaktywny UI pokazuje gałęzie repozytorium


- **Przykłady**:

Za pomocą interaktywnego UI wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

Za pomocą interaktywnego UI wypisz wszystkie chronione gałęzie repozytorium x-cmd/x-cmd

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

wypisz listę gałęzi repozytorium


- **Przykłady**:

Wypisz wszystkie gałęzie repozytorium x-cmd/x-cmd tabelą w terminalu

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

Wypisz wszystkie chronione gałęzie repozytorium x-cmd/x-cmd tabelą w terminalu

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh repo branch ll
```

### x gh repo branch info

pokaż szczegóły gałęzi


- **Przykłady**:

Wypisz szczegóły gałęzi main w repozytorium x-cmd/x-cmd

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **Użycie**:

```sh
x gh repo branch info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch ref

pokaż informacje o referencji gałęzi


- **Przykłady**:

Pokaż informacje o referencji gałęzi main w x-cmd/x-cmd

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **Użycie**:

```sh
x gh repo branch ref <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch create

utwórz gałąź repozytorium


- **Użycie**:

```sh
x gh repo branch create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch default

ustaw domyślną gałąź repozytorium


- **Użycie**:

```sh
x gh repo branch default <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch rename

zmień nazwę gałęzi repozytorium


- **Użycie**:

```sh
x gh repo branch rename <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nowa nazwa gałęzi |


### x gh repo branch rm

usuń gałąź repozytorium


- **Użycie**:

```sh
x gh repo branch rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch protection

zarządzanie chronionymi gałęziami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | lista chronionych gałęzi |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | informacje o chronionej gałęzi |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | ustaw chronioną gałąź repozytorium |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | usuń strategię chronionej gałęzi repozytorium |


### x gh repo branch protection ls

lista chronionych gałęzi


- **Użycie**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

informacje o chronionej gałęzi


- **Użycie**:

```sh
x gh repo branch protection info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch protection set

ustaw chronioną gałąź repozytorium


- **Użycie**:

```sh
x gh repo branch protection set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


### x gh repo branch protection unset

usuń strategię chronionej gałęzi repozytorium


- **Użycie**:

```sh
x gh repo branch protection unset <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |
