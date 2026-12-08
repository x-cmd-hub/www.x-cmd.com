---
url: /pl/mod/tea/team.md
---
# x tea team

zarządzanie zespołami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | Wypisz zespoły bieżącego użytkownika lub organizacji |
| [x tea team info](#x-tea-team-info) | Pobierz informacje o zespole na podstawie nazwy |
| [x tea team create](#x-tea-team-create) | Utworzyć zespół |
| [x tea team edit](#x-tea-team-edit) | Edytuj zespół |
| [x tea team rm](#x-tea-team-rm) | Usuń zespół |
| [x tea team repo](#x-tea-team-repo) | Zarządzanie repozytoriami zespołów organizacji |
| [x tea team member](#x-tea-team-member) | Zarządzanie członkami zespołu |


### x tea team ls

Wypisz zespoły bieżącego użytkownika lub organizacji


- **Przykłady**:

Wypisz zespoły bieżącego użytkownika

```sh
x tea team ls
```

Wypisz zespoły organizacji &lt;org_path&gt;

```sh
x tea team ls --org <org_path>
```

- **Użycie**:

```sh
x tea team ls
```

### x tea team info

Pobierz informacje o zespole na podstawie nazwy


- **Użycie**:

```sh
x tea team info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator zespołu |


### x tea team create

Utworzyć zespół


- **Przykłady**:

Utwórz zespół mający dostęp do kodu

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Użycie**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

Edytuj zespół


- **Użycie**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

Usuń zespół


- **Użycie**:

```sh
x tea team rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | slug zespołu |


### x tea team repo

Zarządzanie repozytoriami zespołów organizacji


- **Przykłady**:

Wypisz repozytoria zespołu

```sh
x tea team repo ls --id <team_id>
```

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | Wypisz repozytoria zespołu |
| [x tea team repo add](#x-tea-team-repo-add) | Dodaj istniejące repozytorium do zespołu |
| [x tea team repo rm](#x-tea-team-repo-rm) | Usuń repozytorium z zespołu organizacji |


### x tea team repo ls

Wypisz repozytoria zespołu


- **Użycie**:

```sh
x tea team repo ls
```

### x tea team repo add

Dodaj istniejące repozytorium do zespołu


- **Przykłady**:

Dodaj istniejące repozytorium &lt;repo&gt; do zespołu

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Użycie**:

```sh
x tea team repo add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x tea team repo rm

Usuń repozytorium z zespołu organizacji


- **Użycie**:

```sh
x tea team repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x tea team member

Zarządzanie członkami zespołu


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | Wyświetlanie członków organizacji w interaktywnym interfejsie |
| [x tea team member add](#x-tea-team-member-add) | Dodaj członka zespołu |
| [x tea team member info](#x-tea-team-member-info) | Wyświetlanie informacji o członku zespołu |
| [x tea team member rm](#x-tea-team-member-rm) | Usuń członka zespołu |


### x tea team member ls

Wyświetlanie członków organizacji w interaktywnym interfejsie


- **Przykłady**:

Wypisz wszystkich członków w interaktywnym interfejsie

```sh
x tea team member ls --team x-cmd/yy
```

- **Użycie**:

```sh
x tea team member ls
```

### x tea team member add

Dodaj członka zespołu


- **Użycie**:

```sh
x tea team member add <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |
| `#n` |  |


### x tea team member info

Wyświetlanie informacji o członku zespołu


- **Użycie**:

```sh
x tea team member info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |


### x tea team member rm

Usuń członka zespołu


- **Użycie**:

```sh
x tea team member rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa użytkownika |
| `#n` |  |
