---
url: /pl/mod/fjo/team.md
---
# x fjo team

Zarządzanie zespołami

## Przykłady

Utwórz zespół z dostępem do kodu

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Wypisz repozytoria zespołu

```sh
x fjo team repo ls --id <team_id>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | Wypisz bieżące zespoły użytkownika lub organizacji |
| [x fjo team info](#x-fjo-team-info) | Pobierz informacje o zespole na podstawie nazwy |
| [x fjo team create](#x-fjo-team-create) | Utworzenie zespołu |
| [x fjo team edit](#x-fjo-team-edit) | Edytowanie zespołu |
| [x fjo team rm](#x-fjo-team-rm) | Usunięcie zespołu |
| [x fjo team repo](#x-fjo-team-repo) | Zarządzanie repozytoriami zespołów organizacji |
| [x fjo team member](#x-fjo-team-member) | Zarządzanie członkami zespołu |


### x fjo team ls

Wypisz bieżące zespoły użytkownika lub organizacji


- **Przykłady**:

Wypisz zespoły bieżącego użytkownika

```sh
x fjo team ls
```

Wypisz zespoły organizacji &lt;org_path&gt;

```sh
x fjo team ls --org <org_path>
```

- **Użycie**:

```sh
x fjo team ls
```

### x fjo team info

Pobierz informacje o zespole na podstawie nazwy


- **Użycie**:

```sh
x fjo team info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator zespołu |


### x fjo team create

Utworzenie zespołu


- **Przykłady**:

Utwórz zespół z dostępem do kodu

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Użycie**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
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


### x fjo team edit

Edytowanie zespołu


- **Użycie**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo team rm

Usunięcie zespołu


- **Użycie**:

```sh
x fjo team rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | slug zespołu |


### x fjo team repo

Zarządzanie repozytoriami zespołów organizacji


- **Przykłady**:

Wypisz repozytoria zespołu

```sh
x fjo team repo ls --id <team_id>
```

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | Wypisz repozytoria zespołu |
| [x fjo team repo add](#x-fjo-team-repo-add) | Dodaj istniejące repozytorium do zespołu |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | Usuń repozytorium z zespołu organizacji |


### x fjo team repo ls

Wypisz repozytoria zespołu


- **Użycie**:

```sh
x fjo team repo ls
```

### x fjo team repo add

Dodaj istniejące repozytorium do zespołu


- **Przykłady**:

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Użycie**:

```sh
x fjo team repo add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x fjo team repo rm

Usuń repozytorium z zespołu organizacji


- **Użycie**:

```sh
x fjo team repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x fjo team member

Zarządzanie członkami zespołu


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | Pokaż członków organizacji w interaktywnym UI |
| [x fjo team member add](#x-fjo-team-member-add) | Dodaj członka zespołu |
| [x fjo team member info](#x-fjo-team-member-info) | Pokaż informacje o członkach zespołu |
| [x fjo team member rm](#x-fjo-team-member-rm) | Usuń członka zespołu |


### x fjo team member ls

Pokaż członków organizacji w interaktywnym UI


- **Przykłady**:

Wypisz wszystkich członków zespołu w interaktywnym UI

```sh
x fjo team member ls --team x-cmd/yy
```

- **Użycie**:

```sh
x fjo team member ls
```

### x fjo team member add

Dodaj członka zespołu


- **Użycie**:

```sh
x fjo team member add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |
| `#n` |  |


### x fjo team member info

Pokaż informacje o członkach zespołu


- **Użycie**:

```sh
x fjo team member info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |


### x fjo team member rm

Usuń członka zespołu


- **Użycie**:

```sh
x fjo team member rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |
| `#n` |  |
