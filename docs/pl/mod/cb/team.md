---
url: /pl/mod/cb/team.md
---
# x cb team

Zarządzanie zespołami

## Przykłady

Utwórz zespół mający dostęp do kodu

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Wypisz repozytoria zespołu

```sh
x cb team repo ls --id <team_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | Wypisz bieżące zespoły użytkownika lub organizacji |
| [x cb team info](#x-cb-team-info) | Pobierz informacje o zespole na podstawie nazwy |
| [x cb team create](#x-cb-team-create) | Utworzenie zespołu |
| [x cb team edit](#x-cb-team-edit) | Edytowanie zespołu |
| [x cb team rm](#x-cb-team-rm) | Usunięcie zespołu |
| [x cb team repo](#x-cb-team-repo) | Zarządzanie repozytoriami zespołów organizacji |
| [x cb team member](#x-cb-team-member) | Zarządzanie członkami zespołu |


### x cb team ls

Wypisz bieżące zespoły użytkownika lub organizacji


- **Przykłady**:

Wypisz zespoły bieżącego użytkownika

```sh
x cb team ls
```

Wypisz zespoły organizacji &lt;org_path&gt;

```sh
x cb team ls --org <org_path>
```

- **Użycie**:

```sh
x cb team ls
```

### x cb team info

Pobierz informacje o zespole na podstawie nazwy


- **Użycie**:

```sh
x cb team info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator zespołu |


### x cb team create

Utworzenie zespołu


- **Przykłady**:

Utwórz zespół z dostępem do kodu

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Użycie**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa zespołu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Zezwól na dostęp do sekcji repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--org` &lt;path&gt; | ścieżka organizacji |
| `--description` &lt;desc&gt; | opis zespołu |
| `--units_map` &lt;json&gt; | Uprawnienia odpowiadające sekcji repozytorium (parametr --units) |
| `--permission` &lt;permission&gt; | Uprawnienia dostępu zespołu |
| `--can_create_org_repo` | Członkowie mogą tworzyć nowe repozytoria w organizacji |
| `--includes_all_repositories` | Zespół ma dostęp do wszystkich repozytoriów |
| `--json`, `-j` | wyświetl surowe dane JSON |


### x cb team edit

Edytowanie zespołu


- **Użycie**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID zespołu |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Zezwól na dostęp do sekcji repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--name` &lt;name&gt; | nazwa zespołu |
| `--description` &lt;desc&gt; | opis zespołu |
| `--units_map` &lt;json&gt; | Uprawnienia odpowiadające sekcji repozytorium (parametr --units) |
| `--permission` &lt;permission&gt; | Uprawnienia dostępu zespołu |
| `--can_create_org_repo` | Członkowie mogą tworzyć nowe repozytoria w organizacji |
| `--includes_all_repositories` | Zespół ma dostęp do wszystkich repozytoriów |
| `--json`, `-j` | wyświetl surowe dane JSON |


### x cb team rm

Usunięcie zespołu


- **Użycie**:

```sh
x cb team rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | slug zespołu |


### x cb team repo

Zarządzanie repozytoriami zespołów organizacji


- **Przykłady**:

Wypisz repozytoria zespołu

```sh
x cb team repo ls --id <team_id>
```

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | Wypisz repozytoria zespołu |
| [x cb team repo add](#x-cb-team-repo-add) | Dodaj istniejące repozytorium do zespołu |
| [x cb team repo rm](#x-cb-team-repo-rm) | Usuń repozytorium z zespołu organizacji |


### x cb team repo ls

Wypisz repozytoria zespołu


- **Użycie**:

```sh
x cb team repo ls
```

### x cb team repo add

Dodaj istniejące repozytorium do zespołu


- **Przykłady**:

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Użycie**:

```sh
x cb team repo add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x cb team repo rm

Usuń repozytorium z zespołu organizacji


- **Użycie**:

```sh
x cb team repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x cb team member

Zarządzanie członkami zespołu


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | Pokaż członków organizacji w interaktywnym UI |
| [x cb team member add](#x-cb-team-member-add) | Dodaj członka zespołu |
| [x cb team member info](#x-cb-team-member-info) | Pokaż informacje o członkach zespołu |
| [x cb team member rm](#x-cb-team-member-rm) | Usuń członka zespołu |


### x cb team member ls

Pokaż członków organizacji w interaktywnym UI


- **Przykłady**:

Wypisz wszystkich członków zespołu w interaktywnym UI

```sh
x cb team member ls --team x-cmd/yy
```

- **Użycie**:

```sh
x cb team member ls
```

### x cb team member add

Dodaj członka zespołu


- **Użycie**:

```sh
x cb team member add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |
| `#n` |  |


### x cb team member info

Pokaż informacje o członkach zespołu


- **Użycie**:

```sh
x cb team member info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |


### x cb team member rm

Usuń członka zespołu


- **Użycie**:

```sh
x cb team member rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |
| `#n` |  |
