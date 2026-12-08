---
url: /pl/mod/gt/org.md
---
# x gt org

Zarządzanie organizacjami

## Przykłady

Wypisz wszystkie organizacje użytkownika

```sh
x gt org ls
```

Dodaj członka &lt;user&gt; do &lt;org&gt; i nadaj mu uprawnienia administratora

```sh
x gt org membership add --org <org> --role admin <user>
```

Wypisz wszystkie publiczne repozytoria organizacji w interaktywnym interfejsie

```sh
x gt org repo ls --type public x-cmd
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

Pokaż zamknięte issue z etykietą "bug" w organizacji x-cmd

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | Lista wszystkich organizacji |
| [x gt org info](#x-gt-org-info) | Pokaż informacje o organizacji |
| [x gt org create](#x-gt-org-create) | Utwórz organizację |
| [x gt org membership](#x-gt-org-membership) | zarządzanie członkostwem w organizacji |
| [x gt org repo](#x-gt-org-repo) | zarządzanie repozytoriami organizacji |
| [x gt org issue](#x-gt-org-issue) | wypisz issue organizacji |
| [x gt org apply](#x-gt-org-apply) | zarządzaj organizacją za pomocą konfiguracji deklaracyjnej |


### x gt org ls

Lista wszystkich organizacji


- **Przykłady**:

Lista wszystkich organizacji użytkownika

```sh
x gt org ls
```

- **Użycie**:

```sh
x gt org ls
```

### x gt org info

Pokaż informacje o organizacji


- **Przykłady**:

Wyświetl informacje o organizacji x-cmd

```sh
x gt org info x-cmd
```

- **Użycie**:

```sh
x gt org info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


### x gt org create

Utwórz organizację


- **Przykłady**:

Utwórz organizację o nazwie &lt;org&gt;

```sh
x gt org create <org>
```

- **Użycie**:

```sh
x gt org create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa organizacji |


### x gt org membership

zarządzanie członkostwem w organizacji


- **Przykłady**:

Wypisz wszystkich członków organizacji w interaktywnym interfejsie

```sh
x gt org membership ls --org x-cmd
```

Dodaj członka &lt;user&gt; do &lt;org&gt; i nadaj mu uprawnienia administratora

```sh
x gt org membership add --org <org> --role admin <user>
```

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x gt org membership rm --org <org> <user>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | Pokaż członkostwo w organizacji w interaktywnym interfejsie |
| [x gt org membership ll](#x-gt-org-membership-ll) | Wypisz członków organizacji |
| [x gt org membership info](#x-gt-org-membership-info) | Pokaż informacje o członkostwie w zespole |
| [x gt org membership add](#x-gt-org-membership-add) | Dodaj członka do organizacji |
| [x gt org membership edit](#x-gt-org-membership-edit) | Zaktualizuj rolę członka organizacji |
| [x gt org membership rm](#x-gt-org-membership-rm) | Usuń członka z organizacji |


### x gt org membership ls

Pokaż członkostwo w organizacji w interaktywnym interfejsie


- **Przykłady**:

Wypisz wszystkich członków organizacji x-cmd w interaktywnym interfejsie

```sh
x gt org membership ls --org x-cmd
```

- **Użycie**:

```sh
x gt org membership|member ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Adres przestrzeni organizacji |
| `--role` &lt;all,member,admin"&gt; | Filtr roli członka |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane CSV |
| `--yml` | Wyświetl dane YML |


### x gt org membership ll

Wypisz członków organizacji


- **Przykłady**:

Wypisz wszystkich członków organizacji x-cmd w tabeli terminala

```sh
x gt org membership ll --org x-cmd
```

- **Użycie**:

```sh
x gt org membership|member ll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Adres przestrzeni organizacji |
| `--role` &lt;all,member,admin"&gt; | Filtr roli członka |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane CSV |
| `--yml` | Wyświetl dane YML |


### x gt org membership info

Pokaż informacje o członkostwie w zespole


- **Przykłady**:

Wyświetl informacje o członku &lt;user&gt; w organizacji &lt;org&gt;

```sh
x gt org membership info --org <org> <user>
```

- **Użycie**:

```sh
x gt org membership|member info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


### x gt org membership add

Dodaj członka do organizacji


- **Przykłady**:

Dodaj członka &lt;user&gt; do &lt;org&gt;

```sh
x gt org membership add --org <org> <user>
```

Dodaj członka &lt;user&gt; do &lt;org&gt; i nadaj mu uprawnienia administratora

```sh
x gt org membership add --org <org> --role admin <user>
```

- **Użycie**:

```sh
x gt org membership|member add <#n> <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` |  |
| `#1` | Ścieżka logowania użytkownika |


### x gt org membership edit

Zaktualizuj rolę członka organizacji


- **Przykłady**:

Edytuj członka &lt;user&gt; w organizacji &lt;org&gt; do uprawnień administratora

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **Użycie**:

```sh
x gt org membership|member edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka logowania użytkownika |


### x gt org membership rm

Usuń członka z organizacji


- **Przykłady**:

Usuń członka &lt;user&gt; z organizacji &lt;org&gt;

```sh
x gt org membership rm --org <org> <user>
```

- **Użycie**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |
| `#n` |  |


### x gt org repo

zarządzanie repozytoriami organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

Zmień repozytorium x-cmd na prywatne

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | pokaż repozytoria organizacji w interaktywnym interfejsie |
| [x gt org repo ll](#x-gt-org-repo-ll) | wypisz repozytoria organizacji |
| [x gt org repo create](#x-gt-org-repo-create) | utwórz repozytorium organizacji |
| [x gt org repo edit](#x-gt-org-repo-edit) | edytuj konfigurację repozytorium organizacji |


### x gt org repo ls

pokaż repozytoria organizacji w interaktywnym interfejsie


- **Przykłady**:

wypisz wszystkie publiczne repozytoria organizacji w interaktywnym interfejsie

```sh
x gt org repo ls --type public x-cmd
```

- **Użycie**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filtruj według typu |
| `--page` &lt;num&gt; | docelowa strona |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt org repo ll

wypisz repozytoria organizacji


- **Przykłady**:

wypisz wszystkie publiczne repozytoria organizacji w tabeli

```sh
x gt org repo ll --type public x-cmd
```

- **Użycie**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka organizacji |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filtruj według typu |
| `--page` &lt;num&gt; | docelowa strona |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt org repo create

utwórz repozytorium organizacji


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

Utwórz repozytorium &lt;repo_name&gt; w organizacji &lt;org_path&gt;

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **Użycie**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Ścieżka przestrzeni organizacji |
| `-p`, `--path` &lt;path&gt; | Ścieżka repozytorium |
| `--description` &lt;desc&gt; | Opis repozytorium |
| `--homepage` &lt;url&gt; | Strona główna repozytorium |
| `--gitignore_template` &lt;template_name&gt; | Szablon Git Ignore |
| `--license_template` &lt;license_name&gt; | Szablon licencji |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--no_issue` | Zabronij issues w repozytorium |
| `--no_wiki` | Zabronij wiki w repozytorium |
| `--no_comment` | Zabronij komentarzy w repozytorium |
| `--auto_init` | Zainicjuj repozytorium z README |


### x gt org repo edit

edytuj konfigurację repozytorium organizacji


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

zmień nazwę repozytorium "x-cmd" na "myrepo"

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **Użycie**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--name` &lt;rename&gt; | Zmień nazwę repozytorium |
| `--access` &lt;private,public&gt; | Dostęp do repozytorium |
| `-p`, `--path` &lt;path&gt; | Ścieżka repozytorium |
| `--description` &lt;desc&gt; | Opis repozytorium |
| `--homepage` &lt;url&gt; | Strona główna repozytorium |
| `--default_branch` &lt;branch_name&gt; | Domyślna gałąź repozytorium |
| `--default_merge_method` &lt;way&gt; | Domyślny sposób scalania PR w repozytorium |
| `--no_issue` | Zabronić issue w repozytorium |
| `--no_wiki` | Zabronić wiki w repozytorium |
| `--no_comment` | Zabronić komentarzy w repozytorium |
| `--no_security_hole` | Zabronić publicznego dostępu do issue repozytorium |
| `--no_pull_requests` | Zabronić pull request w repozytorium |
| `--no_online_edit` | Zabronić edycji online w repozytorium |
| `--no_lightweight_pr` | Zabronić uproszczonych pull request w repozytorium |
| `--yes`, `-y` | Pomiń pytanie o zmianę dostępu na prywatny w wierszu poleceń |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt org issue

wypisz issue organizacji


- **Przykłady**:

wypisz issue organizacji x-cmd

```sh
x gt org issue --org x-cmd
```

wyświetl zamknięte issue z etykietą "bug" w organizacji x-cmd

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **Użycie**:

```sh
x gt org issue [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Ścieżka organizacji |
| `--direction` &lt;asc,desc&gt; | Kierunek sortowania |
| `--sort` &lt;created,updated&gt; | Sposób sortowania |
| `--state` &lt;open,progressing,closed,rejected&gt; | Stan issue |
| `--filter` &lt;assigned,created,all&gt; | Filtr issue |
| `--labels` &lt;label(separator ,)&gt; | Filtr etykiet |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt org apply

zarządzaj organizacją za pomocą konfiguracji deklaracyjnej


- **Przykłady**:

użyj org.yml do zarządzania organizacją za pomocą konfiguracji deklaracyjnej

```sh
x gt org apply ./org.yml
```

użyj org.yml do zarządzania organizacją i ustaw użytkownika 'bot' z konfiguracji jako alias 'x-cmd-bot'

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

użyj deklaracyjnej konfiguracji ze standardowego wejścia do zarządzania organizacją

```sh
cat ./org.yml | x gt org apply -
```

- **Użycie**:

```sh
x gt org apply <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka pliku deklaracji (yml, json), stdin '-' |
| `#n` | lista nazw aliasów |
