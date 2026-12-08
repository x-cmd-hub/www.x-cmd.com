---
url: /pl/mod/tea/org.md
---
# x tea org

zarządzanie organizacjami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | Wypisz wszystkie organizacje |
| [x tea org info](#x-tea-org-info) | Pokaż szczegółowe informacje o organizacji |
| [x tea org member](#x-tea-org-member) | Zarządzanie członkostwem w organizacjach |
| [x tea org repo](#x-tea-org-repo) | Wypisz wszystkie repozytoria |


### x tea org ls

Wypisz wszystkie organizacje


- **Użycie**:

```sh
x tea org ls
```

### x tea org info

Pokaż szczegółowe informacje o organizacji


- **Przykłady**:

Wypisz szczegóły organizacji x-cmd

```sh
x tea org info x-cmd
```

- **Użycie**:

```sh
x tea org info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x tea org member

Zarządzanie członkostwem w organizacjach


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | Pokaż członkostwo w organizacji w interaktywnym UI |
| [x tea org member ll](#x-tea-org-member-ll) | Wypisz członków organizacji |
| [x tea org member rm](#x-tea-org-member-rm) | Usuń członkostwo w organizacji |


### x tea org member ls

Pokaż członkostwo w organizacji w interaktywnym UI


- **Przykłady**:

Wypisz wszystkich członków organizacji w interaktywnym UI

```sh
x tea org membership ls --org mnnnx
```

- **Użycie**:

```sh
x tea org member|membership ls
```

### x tea org member ll

Wypisz członków organizacji


- **Przykłady**:

Wypisz wszystkich członków organizacji w tabeli terminala

```sh
x tea org membership ll --org mnnnx
```

- **Użycie**:

```sh
x tea org member|membership ll
```

### x tea org member rm

Usuń członkostwo w organizacji


- **Użycie**:

```sh
x tea org member|membership rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |


### x tea org repo

Wypisz wszystkie repozytoria


- **Przykłady**:

Wypisz wszystkie prywatne repozytoria organizacji w interaktywnym UI

```sh
x tea org repo ls x-cmd
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | Pokaż repozytoria organizacji w interaktywnym UI |
| [x tea org repo ll](#x-tea-org-repo-ll) | Wypisz repozytoria organizacji |
| [x tea org repo create](#x-tea-org-repo-create) | Utwórz repozytorium w organizacji |


### x tea org repo ls

Pokaż repozytoria organizacji w interaktywnym UI


- **Użycie**:

```sh
x tea org repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka organizacji |


### x tea org repo ll

Wypisz repozytoria organizacji


- **Użycie**:

```sh
x tea org repo ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka organizacji |


### x tea org repo create

Utwórz repozytorium w organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x tea org repo create <org_path>/<repo_name>
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **Użycie**:

```sh
x tea org repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |
