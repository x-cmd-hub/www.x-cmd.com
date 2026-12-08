---
url: /pl/mod/fjo/org.md
---
# x fjo org

Zarządzanie organizacjami

## Przykłady

Wypisz wszystkie organizacje użytkownika

```sh
x fjo org ls
```

Wypisz wszystkich członków organizacji w interaktywnym interfejsie

```sh
x fjo org membership ls --org x-cmd
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Wypisz wszystkie repozytoria organizacji w interaktywnym interfejsie

```sh
x fjo org repo ls x-cmd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | Wyświetl wszystkie organizacje |
| [x fjo org info](#x-fjo-org-info) | Pokaż informacje o organizacji |
| [x fjo org member](#x-fjo-org-member) | zarządzanie członkami organizacji |
| [x fjo org repo](#x-fjo-org-repo) | zarządzanie repozytoriami organizacji |


### x fjo org ls

Wyświetl wszystkie organizacje


- **Przykłady**:

Wyświetl wszystkie organizacje użytkownika

```sh
x fjo org ls
```

Wyświetl wszystkie organizacje użytkownika &lt;user&gt;

```sh
x fjo org ls --user <user>
```

- **Użycie**:

```sh
x fjo org ls
```

### x fjo org info

Pokaż informacje o organizacji


- **Przykłady**:

Wyświetl szczegóły organizacji x-cmd

```sh
x fjo org info x-cmd
```

- **Użycie**:

```sh
x fjo org info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x fjo org member

zarządzanie członkami organizacji


- **Przykłady**:

Wyświetl wszystkich członków organizacji w interaktywnym UI

```sh
x fjo org membership ls --org x-cmd
```

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x fjo org membership rm --org <org> <user>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | Pokaż członkostwo w organizacji w interaktywnym UI |
| [x fjo org member ll](#x-fjo-org-member-ll) | Wyświetl członków organizacji |
| [x fjo org member rm](#x-fjo-org-member-rm) | Usuń członkostwo w organizacji |


### x fjo org member ls

Pokaż członkostwo w organizacji w interaktywnym UI


- **Przykłady**:

Wyświetl wszystkich członków organizacji x-cmd przy użyciu interaktywnego UI

```sh
x fjo org membership ls --org x-cmd
```

- **Użycie**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

Wyświetl członków organizacji


- **Przykłady**:

Wyświetl wszystkich członków organizacji x-cmd w tabeli terminala

```sh
x fjo org membership ll --org x-cmd
```

- **Użycie**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

Usuń członkostwo w organizacji


- **Przykłady**:

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x fjo org membership rm --org <org> <user>
```

- **Użycie**:

```sh
x fjo org member|membership rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |


### x fjo org repo

zarządzanie repozytoriami organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Zmień repozytorium x-cmd na prywatne

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | Pokaż repozytoria organizacji w interaktywnym UI |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | Wyświetl repozytoria organizacji |
| [x fjo org repo create](#x-fjo-org-repo-create) | Utwórz repozytorium organizacji |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | Edytuj konfigurację repozytorium organizacji |


### x fjo org repo ls

Pokaż repozytoria organizacji w interaktywnym UI


- **Przykłady**:

Wyświetl wszystkie repozytoria organizacji w interaktywnym UI

```sh
x fjo org repo ls x-cmd
```

- **Użycie**:

```sh
x fjo org repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka organizacji |


### x fjo org repo ll

Wyświetl repozytoria organizacji


- **Przykłady**:

Wyświetl wszystkie repozytoria organizacji w tabeli

```sh
x fjo org repo ll x-cmd
```

- **Użycie**:

```sh
x fjo org repo ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka organizacji |


### x fjo org repo create

Utwórz repozytorium organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **Użycie**:

```sh
x fjo org repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x fjo org repo edit

Edytuj konfigurację repozytorium organizacji


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

Zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **Użycie**:

```sh
x fjo org repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
