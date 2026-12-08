---
url: /pl/mod/gt/enterprise.md
---
# x gt enterprise

Zarządzanie przedsiębiorstwami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | Wszystkie przedsiębiorstwa |
| [x gt enterprise info](#x-gt-enterprise-info) | Pokaż szczegółowe informacje o przedsiębiorstwie |
| [x gt enterprise repo](#x-gt-enterprise-repo) | Zarządzanie repozytoriami przedsiębiorstw |
| [x gt enterprise member](#x-gt-enterprise-member) | Zarządzanie członkami przedsiębiorstwa |
| [x gt enterprise issue](#x-gt-enterprise-issue) | Zarządzanie issue przedsiębiorstwa |


### x gt enterprise ls

Wszystkie przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

Pokaż szczegółowe informacje o przedsiębiorstwie


- **Użycie**:

```sh
x gt enterprise|ent info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres przestrzeni przedsiębiorstwa |


### x gt enterprise repo

Zarządzanie repozytoriami przedsiębiorstw


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | Wypisz repozytoria przedsiębiorstw |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | Interaktywny interfejs z repozytoriami przedsiębiorstwa |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | Utwórz repozytorium przedsiębiorstwa |


### x gt enterprise repo ls

Wypisz repozytoria przedsiębiorstw


- **Użycie**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres przestrzeni przedsiębiorstwa |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | Filtruj według typu repozytorium |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--direct` | Pobierz tylko bezpośrednie repozytoria |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane CSV |
| `--yml` | Wyświetl dane YML |


### x gt enterprise repo ll

Interaktywny interfejs z repozytoriami przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres przestrzeni przedsiębiorstwa |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | Typ |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--direct` | Pobierz tylko bezpośrednie repozytoria |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane CSV |
| `--yml` | Wyświetl dane YML |


### x gt enterprise repo create

Utwórz repozytorium przedsiębiorstwa


- **Przykłady**:

Utwórz repozytorium &lt;repo_name&gt; w przedsiębiorstwie &lt;enterprise&gt;

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

Utwórz repozytorium &lt;repo_name&gt; w przedsiębiorstwie &lt;enterprise&gt;

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **Użycie**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | Adres przestrzeni przedsiębiorstwa |
| `-p`, `--path` &lt;repo_path&gt; | Ścieżka repozytorium |
| `--access` &lt;private,public,innerSource&gt; | Dostęp do repozytorium |
| `--description` &lt;desc&gt; | Opis |
| `--homepage` &lt;url&gt; | Strona główna |
| `--gitignore_template` &lt;template_name&gt; | Szablon Git Ignore |
| `--license_template` &lt;license_name&gt; | Szablon licencji |
| `--project_creator` &lt;username&gt; | Menedżer repozytorium |
| `--members` &lt;login or email(separator ,)&gt; | Członkowie(nazwa użytkownika lub e-mail) |
| `--no_issue` | Zabierz issue w repozytorium |
| `--no_wiki` | Zabierz wiki w repozytorium |
| `--no_comment` | Zabierz komentarze w repozytorium |
| `--auto_init` | Zainicjuj repozytorium plikiem README |
| `--outsourced` | Oznacz repozytorium jako zewnętrzne |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt enterprise member

Zarządzanie członkami przedsiębiorstwa


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | Interaktywny interfejs z repozytoriami członków przedsiębiorstwa |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | Wypisz członków przedsiębiorstwa |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | Dodaj członka przedsiębiorstwa |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | Edytuj informacje o członku przedsiębiorstwa |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | Pokaż informacje o użytkowniku członka |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | Usuń członka |


### x gt enterprise member ls

Interaktywny interfejs z repozytoriami członków przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adres przestrzeni przedsiębiorstwa |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtruj według typu roli |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane CSV |
| `--yml` | Wyświetl dane YML |


### x gt enterprise member ll

Wypisz członków przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adres przestrzeni przedsiębiorstwa |
| `--role` &lt;all&#124;member&#124;admin&gt; | Filtruj według typu roli |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |
| `--csv` | Wyświetl dane CSV |
| `--yml` | Wyświetl dane YML |


### x gt enterprise member add

Dodaj członka przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres logowania użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adres przestrzeni przedsiębiorstwa |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | Rola członka |
| `--email` &lt;email&gt; | E-mail członka |
| `--name` &lt;mark_name&gt; | Prawdziwe imię członka(nazwa oznaczenia) |


### x gt enterprise member edit

Edytuj informacje o członku przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres logowania użytkownika |


### x gt enterprise member info

Pokaż informacje o użytkowniku członka


- **Użycie**:

```sh
x gt enterprise|ent member info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres logowania użytkownika |


### x gt enterprise member rm

Usuń członka


- **Użycie**:

```sh
x gt enterprise|ent member rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Adres logowania użytkownika |


### x gt enterprise issue

Zarządzanie issue przedsiębiorstwa


- **Przykłady**:

Wypisz wszystkie otwarte issue w przedsiębiorstwie &lt;enterprise&gt; przypisane do &lt;username&gt;

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | Wypisz issue przedsiębiorstwa |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | Pobierz informacje o issue przedsiębiorstwa |


### x gt enterprise issue ls

Wypisz issue przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | Adres przestrzeni przedsiębiorstwa |
| `--direction` &lt;asc,desc&gt; | Kierunek sortowania |
| `--sort` &lt;created,updated&gt; | Metoda sortowania |
| `--state` &lt;open,progressing,closed,rejected&gt; | Stan issue |
| `--labels` &lt;label(separator ,)&gt; | Filtr etykiet |
| `--milestone` &lt;id&gt; | ID kamienia milowego |
| `--assignee` &lt;username&gt; | Przypisany |
| `--creator` &lt;username&gt; | Twórca |
| `--program` &lt;project_name&gt; | Nazwa programu |
| `--page` &lt;num&gt; | Strona docelowa |
| `--per_page` &lt;num&gt; | Liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gt enterprise issue info

Pobierz informacje o issue przedsiębiorstwa


- **Użycie**:

```sh
x gt enterprise|ent issue info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Numer issue(rozróżniaj wielkość liter. Bez #) |
