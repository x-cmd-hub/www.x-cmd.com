---
url: /pl/mod/gh/team.md
---
# x gh team

zarządzanie zespołami

## Przykłady

Wypisz zespoły bieżącego użytkownika

```sh
x gh team ls
```

Wypisz zespoły organizacji &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | Wypisz zespoły bieżącego użytkownika lub organizacji |
| [x gh team info](#x-gh-team-info) | Pobierz informacje o zespole według nazwy |
| [x gh team create](#x-gh-team-create) | Utwórz zespół |
| [x gh team edit](#x-gh-team-edit) | Edytuj zespół |
| [x gh team rm](#x-gh-team-rm) | Usuń zespół |
| [x gh team child](#x-gh-team-child) | Wypisz podzespoły wskazanego zespołu |
| [x gh team repo](#x-gh-team-repo) | Zarządzanie repozytoriami zespołu organizacji |


### x gh team ls

Wypisz zespoły bieżącego użytkownika lub organizacji


- **Przykłady**:

Wypisz zespoły bieżącego użytkownika

```sh
x gh team ls
```

Wypisz zespoły organizacji &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

- **Użycie**:

```sh
x gh team ls
```

### x gh team info

Pobierz informacje o zespole według nazwy


- **Użycie**:

```sh
x gh team info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug zespołu |


### x gh team create

Utwórz zespół


- **Użycie**:

```sh
x gh team create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa zespołu |


### x gh team edit

Edytuj zespół


- **Użycie**:

```sh
x gh team edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug zespołu do edycji |


### x gh team rm

Usuń zespół


- **Użycie**:

```sh
x gh team rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug zespołu |


### x gh team child

Wypisz podzespoły wskazanego zespołu


- **Użycie**:

```sh
x gh team child <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Slug zespołu |


### x gh team repo

Zarządzanie repozytoriami zespołu organizacji


- **Przykłady**:

Wypisz repozytoria zespołu widoczne dla uwierzytelnionego użytkownika

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

Dodaj istniejące repozytoria &lt;repo_1&gt; &lt;repo_2&gt; do zespołu

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | Wypisz repozytoria zespołu widoczne dla uwierzytelnionego użytkownika |
| [x gh team repo check](#x-gh-team-repo-check) | Sprawdź, czy zespół ma uprawnienia do repozytorium |
| [x gh team repo add](#x-gh-team-repo-add) | Dodaj istniejące repozytorium do zespołu |
| [x gh team repo edit](#x-gh-team-repo-edit) | Zaktualizuj uprawnienia zespołu w repozytorium |
| [x gh team repo rm](#x-gh-team-repo-rm) | Usuń repozytorium z zespołu organizacji |


### x gh team repo ls

Wypisz repozytoria zespołu widoczne dla uwierzytelnionego użytkownika


- **Użycie**:

```sh
x gh team repo ls
```

### x gh team repo check

Sprawdź, czy zespół ma uprawnienia do repozytorium


- **Użycie**:

```sh
x gh team repo check <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | 'Nazwa repozytorium' |


### x gh team repo add

Dodaj istniejące repozytorium do zespołu


- **Przykłady**:

Dodaj istniejące repozytoria &lt;repo_1&gt; &lt;repo_2&gt; do zespołu

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Użycie**:

```sh
x gh team repo add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | 'Nazwa repozytorium' |


### x gh team repo edit

Zaktualizuj uprawnienia zespołu w repozytorium


- **Użycie**:

```sh
x gh team repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | 'Nazwa repozytorium' |


### x gh team repo rm

Usuń repozytorium z zespołu organizacji


- **Użycie**:

```sh
x gh team repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | 'Nazwa repozytorium' |
