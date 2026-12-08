---
url: /pl/mod/cb/org.md
---
# x cb org

Zarządzanie organizacjami

## Przykłady

Wypisz wszystkie organizacje użytkownika

```sh
x cb org ls
```

Wypisz wszystkich członków organizacji za pomocą interaktywnego interfejsu

```sh
x cb org membership ls --org x-cmd
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Wypisz wszystkie repozytoria organizacji za pomocą interaktywnego interfejsu

```sh
x cb org repo ls x-cmd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | Wyświetl wszystkie organizacje |
| [x cb org info](#x-cb-org-info) | Pokaż informacje o organizacji |
| [x cb org member](#x-cb-org-member) | zarządzanie członkami organizacji |
| [x cb org repo](#x-cb-org-repo) | zarządzanie repozytoriami organizacji |


### x cb org ls

Wyświetl wszystkie organizacje


- **Przykłady**:

Wyświetl wszystkie organizacje użytkownika

```sh
x cb org ls
```

Wyświetl wszystkie organizacje użytkownika &lt;user&gt;

```sh
x cb org ls --user <user>
```

- **Użycie**:

```sh
x cb org ls
```

### x cb org info

Pokaż informacje o organizacji


- **Przykłady**:

Wyświetl szczegóły organizacji x-cmd

```sh
x cb org info x-cmd
```

- **Użycie**:

```sh
x cb org info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x cb org member

zarządzanie członkami organizacji


- **Przykłady**:

Wyświetl wszystkich członków organizacji w interaktywnym UI

```sh
x cb org membership ls --org x-cmd
```

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | Pokaż członkostwo w organizacji w interaktywnym UI |
| [x cb org member ll](#x-cb-org-member-ll) | Wyświetl członków organizacji |
| [x cb org member rm](#x-cb-org-member-rm) | Usuń członkostwo w organizacji |


### x cb org member ls

Pokaż członkostwo w organizacji w interaktywnym UI


- **Przykłady**:

Wyświetl wszystkich członków organizacji x-cmd przy użyciu interaktywnego UI

```sh
x cb org membership ls --org x-cmd
```

- **Użycie**:

```sh
x cb org member|membership ls
```

### x cb org member ll

Wyświetl członków organizacji


- **Przykłady**:

Wyświetl wszystkich członków organizacji x-cmd w tabeli terminala

```sh
x fjo org membership ll --org x-cmd
```

- **Użycie**:

```sh
x cb org member|membership ll
```

### x cb org member rm

Usuń członkostwo w organizacji


- **Przykłady**:

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Użycie**:

```sh
x cb org member|membership rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |


### x cb org repo

zarządzanie repozytoriami organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Zmień repozytorium x-cmd na prywatne

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | Pokaż repozytoria organizacji w interaktywnym UI |
| [x cb org repo ll](#x-cb-org-repo-ll) | Wyświetl repozytoria organizacji |
| [x cb org repo create](#x-cb-org-repo-create) | Utwórz repozytorium organizacji |
| [x cb org repo edit](#x-cb-org-repo-edit) | Edytuj konfigurację repozytorium organizacji |


### x cb org repo ls

Pokaż repozytoria organizacji w interaktywnym UI


- **Przykłady**:

Wyświetl wszystkie repozytoria organizacji w interaktywnym UI

```sh
x cb org repo ls x-cmd
```

- **Użycie**:

```sh
x cb org repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka organizacji |


### x cb org repo ll

Wyświetl repozytoria organizacji


- **Przykłady**:

Wyświetl wszystkie repozytoria organizacji w tabeli

```sh
x cb org repo ll x-cmd
```

- **Użycie**:

```sh
x cb org repo ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka organizacji |


### x cb org repo create

Utwórz repozytorium organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Użycie**:

```sh
x cb org repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x cb org repo edit

Edytuj konfigurację repozytorium organizacji


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

Zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Użycie**:

```sh
x cb org repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
