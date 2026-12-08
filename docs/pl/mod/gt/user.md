---
url: /pl/mod/gt/user.md
---
# x gt user

Zarządzanie użytkownikami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | Pokaż informacje o użytkowniku |
| [x gt user email](#x-gt-user-email) | Lista e-maili bieżącego użytkownika |
| [x gt user issue](#x-gt-user-issue) | Lista issues użytkownika |
| [x gt user ssh](#x-gt-user-ssh) | Zarządzanie kluczami publicznymi użytkownika |
| [x gt user repo](#x-gt-user-repo) | Zarządzanie repozytoriami użytkownika |


### x gt user info

Pokaż informacje o użytkowniku


- **Przykłady**:

Pokaż informacje o bieżącym użytkowniku

```sh
x gt user info
```

Pokaż informacje o użytkowniku &lt;username&gt;

```sh
x gt user info <username>
```

- **Użycie**:

```sh
x gt user info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Logowanie użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt user email

Lista e-maili bieżącego użytkownika


- **Użycie**:

```sh
x gt user email [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt user issue

Lista issues użytkownika


- **Użycie**:

```sh
x gt user issue [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | Filtr issues |
| `--state` &lt;state&gt; | Stan issue |
| `--direction` &lt;desc,asc&gt; | Kierunek sortowania |
| `--labels` &lt;labels(separator ,)&gt; | Filtruj według etykiet |
| `--since` &lt;ISO 8601&gt; | Czas rozpoczęcia aktualizacji |
| `--schedule` &lt;ISO 8601&gt; | Planowana data rozpoczęcia |
| `--deadline` &lt;ISO 8601&gt; | Planowana data wykonania |
| `--created_at` &lt;ISO 8601&gt; | Czas utworzenia issue |
| `--finished_at` &lt;ISO 8601&gt; | Czas ukończenia issue |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt user ssh

Zarządzanie kluczami publicznymi użytkownika


- **Przykłady**:

Lista kluczy publicznych SSH bieżącego użytkownika

```sh
x gt user ssh ls
```

Przekaż klucz publiczny przez stdin, aby utworzyć klucz publiczny SSH

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | Lista kluczy publicznych SSH użytkownika |
| [x gt user ssh create](#x-gt-user-ssh-create) | Utwórz klucz publiczny SSH dla użytkownika |
| [x gt user ssh info](#x-gt-user-ssh-info) | Wyświetl informacje o kluczu publicznym SSH |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | Usuń klucz publiczny SSH użytkownika |


### x gt user ssh ls

Lista kluczy publicznych SSH użytkownika


- **Użycie**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Określ nazwę użytkownika. domyślnie bieżący użytkownik |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane csv |
| `--yml` | Wyświetl dane yml |


### x gt user ssh create

Utwórz klucz publiczny SSH dla użytkownika


- **Przykłady**:

Utwórz klucz publiczny SSH o nazwie &lt;title&gt;

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

Przekaż klucz publiczny SSH przez stdin, aby go utworzyć

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **Użycie**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz publiczny SSH, stdin '-' |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--title` &lt;title&gt; | Opisowa nazwa nowego klucza. domyślnie jest prefiks klucza |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt user ssh info

Wyświetl informacje o kluczu publicznym SSH


- **Użycie**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza publicznego (uzyskaj przez `x gt user ssh ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt user ssh rm

Usuń klucz publiczny SSH użytkownika


- **Użycie**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator klucza publicznego (uzyskaj przez `x gt user ssh ls`) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yes`, `-y` | Ignoruj monitę potwierdzania usunięcia |


### x gt user repo

Zarządzanie repozytoriami użytkownika


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | Lista repozytoriów użytkownika |
| [x gt user repo ls](#x-gt-user-repo-ls) | Interaktywny UI do wyświetlania repozytoriów użytkownika |
| [x gt user repo create](#x-gt-user-repo-create) | Utwórz repozytorium dla bieżącego użytkownika |


### x gt user repo ll

Lista repozytoriów użytkownika


- **Przykłady**:

Lista repozytoriów bieżącego użytkownika

```sh
x gt user repo ls
```

Lista repozytoriów użytkownika &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Użycie**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Logowanie użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtruj według typu repozytorium |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtruj według przynależności repozytorium |
| `--direction` &lt;direction_way&gt; | Kierunek sortowania |
| `--sort` &lt;sort_way&gt; | Sposób sortowania |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane csv |
| `--yml` | Wyświetl dane yml |


### x gt user repo ls

Interaktywny UI do wyświetlania repozytoriów użytkownika


- **Przykłady**:

Interaktywny UI do wyświetlania repozytoriów bieżącego użytkownika

```sh
x gt user repo ls
```

Interaktywny UI do wyświetlania repozytoriów użytkownika &lt;username&gt;

```sh
x gt user repo ls <username>
```

- **Użycie**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Logowanie użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | Filtruj według typu repozytorium |
| `--affiliation` &lt;owner,organization_member...&gt; | Filtruj według przynależności repozytorium |
| `--direction` &lt;direction_way&gt; | Kierunek sortowania |
| `--sort` &lt;sort_way&gt; | Sposób sortowania |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |


### x gt user repo create

Utwórz repozytorium dla bieżącego użytkownika


- **Użycie**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--access` &lt;private,public&gt; | Dostęp do repozytorium |
| `-p`, `--path` &lt;path&gt; | Ścieżka repozytorium |
| `--description` &lt;desc&gt; | Opis repozytorium |
| `--homepage` &lt;url&gt; | Strona główna repozytorium |
| `--gitignore_template` &lt;template_name&gt; | Szablon Git Ignore |
| `--license_template` &lt;license_name&gt; | Szablon licencji |
| `--no_issue` | Zabronię issues w repozytorium |
| `--no_wiki` | Zabronię wiki w repozytorium |
| `--no_comment` | Zabronię komentarzy w repozytorium |
| `--auto_init` | Zainicjuj repozytorium z README |
| `--json`, `-j` | Wyświetl surowe dane JSON |
