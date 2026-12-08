---
url: /pl/mod/gh/org.md
---
# x gh org

zarządzanie organizacjami

## Przykłady

Wypisz wszystkie organizacje użytkownika

```sh
x gh org ls
```

Dodaj członka &lt;user&gt; do &lt;org&gt; i nadaj mu uprawnienia administratora

```sh
x gh org membership add --org <org> --role admin <user>
```

Wypisz wszystkie publiczne repozytoria organizacji w interaktywnym interfejsie

```sh
x gh org repo ls --type public x-cmd
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

Wyświetl zamknięte zgłoszenia z etykietą "bug" w organizacji x-cmd

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | Lista wszystkich organizacji |
| [x gh org info](#x-gh-org-info) | Pokaż informacje o organizacji |
| [x gh org membership](#x-gh-org-membership) | zarządzanie członkostwem w organizacji |
| [x gh org repo](#x-gh-org-repo) | zarządzanie repozytoriami organizacji |
| [x gh org issue](#x-gh-org-issue) | wypisz issue organizacji |
| [x gh org apply](#x-gh-org-apply) | zarządzaj organizacją za pomocą konfiguracji deklaracyjnej |


### x gh org ls

Lista wszystkich organizacji


- **Przykłady**:

Lista wszystkich organizacji użytkownika

```sh
x gh org ls
```

Lista wszystkich organizacji &lt;user&gt;

```sh
x gh org ls --user <user>
```

- **Użycie**:

```sh
x gh org ls
```

### x gh org info

Pokaż informacje o organizacji


- **Przykłady**:

Wyświetl informacje o organizacji x-cmd

```sh
x gh org info x-cmd
```

- **Użycie**:

```sh
x gh org info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x gh org membership

zarządzanie członkostwem w organizacji


- **Przykłady**:

Wypisz wszystkich członków organizacji w interaktywnym interfejsie

```sh
x gh org membership ls --org x-cmd
```

Dodaj członka &lt;user&gt; do &lt;org&gt; i nadaj mu uprawnienia administratora

```sh
x gh org membership add --org <org> --role admin <user>
```

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x gh org membership rm --org <org> <user>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | Pokaż członkostwo w organizacji w interaktywnym interfejsie |
| [x gh org membership ll](#x-gh-org-membership-ll) | Wypisz członków organizacji |
| [x gh org membership add](#x-gh-org-membership-add) | Dodaj członka do organizacji |
| [x gh org membership edit](#x-gh-org-membership-edit) | Zaktualizuj rolę członka organizacji |
| [x gh org membership info](#x-gh-org-membership-info) | Pokaż informacje o członkostwie w zespole |
| [x gh org membership rm](#x-gh-org-membership-rm) | Usuń członka z organizacji |


### x gh org membership ls

Pokaż członkostwo w organizacji w interaktywnym interfejsie


- **Przykłady**:

Wypisz wszystkich członków organizacji x-cmd w interaktywnym interfejsie

```sh
x gh org membership ls --org x-cmd
```

- **Użycie**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

Wypisz członków organizacji


- **Przykłady**:

Wypisz wszystkich członków organizacji x-cmd w tabeli terminala

```sh
x gh org membership ll --org x-cmd
```

- **Użycie**:

```sh
x gh org membership|member ll
```

### x gh org membership add

Dodaj członka do organizacji


- **Przykłady**:

Dodaj członka &lt;user&gt; do &lt;org&gt;

```sh
x gh org membership add --org <org> <user>
```

Dodaj członka &lt;user&gt; do &lt;org&gt; i nadaj mu uprawnienia administratora

```sh
x gh org membership add --org <org> --role admin <user>
```

- **Użycie**:

```sh
x gh org membership|member add <#n> <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | ścieżka logowania użytkownika |
| `#1` | ścieżka logowania użytkownika |


### x gh org membership edit

Zaktualizuj rolę członka organizacji


- **Przykłady**:

Edytuj członka &lt;user&gt; w organizacji &lt;org&gt; do uprawnień administratora

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **Użycie**:

```sh
x gh org membership|member edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


### x gh org membership info

Pokaż informacje o członkostwie w zespole


- **Przykłady**:

Wyświetl informacje o członku &lt;user&gt; w organizacji &lt;org&gt;

```sh
x gh org membership info --org <org> <user>
```

- **Użycie**:

```sh
x gh org membership|member info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


### x gh org membership rm

Usuń członka z organizacji


- **Przykłady**:

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x gh org membership rm --org <org> <user>
```

- **Użycie**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` | ścieżka logowania użytkownika |


### x gh org repo

zarządzanie repozytoriami organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

Zmień repozytorium x-cmd na prywatne

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | pokaż repozytoria organizacji w interaktywnym interfejsie |
| [x gh org repo ll](#x-gh-org-repo-ll) | wypisz repozytoria organizacji |
| [x gh org repo create](#x-gh-org-repo-create) | utwórz repozytorium organizacji |
| [x gh org repo edit](#x-gh-org-repo-edit) | edytuj konfigurację repozytorium organizacji |


### x gh org repo ls

pokaż repozytoria organizacji w interaktywnym interfejsie



::: tip `--type` zwraca repozytoria określonego typu:
* forks: zwraca repozytoria typu fork
* sources: zwraca własne repozytoria źródłowe z wyjątkiem typu fork
* member: zwraca repozytoria, których jest się członkiem
:::


- **Przykłady**:

wypisz wszystkie publiczne repozytoria organizacji w interaktywnym interfejsie

```sh
x gh org repo ls --type public x-cmd
```

- **Użycie**:

```sh
x gh org repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x gh org repo ll

wypisz repozytoria organizacji



::: tip `--type` zwraca repozytoria określonego typu:
* forks: zwraca repozytoria typu fork
* sources: zwraca własne repozytoria źródłowe z wyjątkiem typu fork
* member: zwraca repozytoria, których jest się członkiem
:::


- **Przykłady**:

wypisz wszystkie publiczne repozytoria organizacji w tabeli

```sh
x gh org repo ll --type public x-cmd
```

- **Użycie**:

```sh
x gh org repo ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x gh org repo create

utwórz repozytorium organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **Użycie**:

```sh
x gh org repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


### x gh org repo edit

edytuj konfigurację repozytorium organizacji


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh org repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | '&lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt;' |


### x gh org issue

wypisz issue organizacji


- **Przykłady**:

wypisz issue organizacji x-cmd

```sh
x gh org issue --org x-cmd
```

wyświetl zamknięte issue z etykietą "bug" w organizacji x-cmd

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **Użycie**:

```sh
x gh org issue
```

### x gh org apply

zarządzaj organizacją za pomocą konfiguracji deklaracyjnej


- **Przykłady**:

użyj org.yml do zarządzania organizacją za pomocą konfiguracji deklaracyjnej

```sh
x gh org apply ./org.yml
```

użyj org.yml do zarządzania organizacją i zastąp nazwę aliasu użytkownika 'bot' z konfiguracji nazwą 'x-cmd-bot'

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

użyj deklaracyjnej konfiguracji ze standardowego wejścia do zarządzania organizacją

```sh
cat ./org.yml | x gh org apply -
```

- **Użycie**:

```sh
x gh org apply <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka pliku deklaracji (yml, json), stdin '-' |
| `#n` | lista zastąpień aliasów |
