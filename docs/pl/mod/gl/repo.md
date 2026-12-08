---
url: /pl/mod/gl/repo.md
---
# x gl repo

Zarządzanie repozytoriami

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | Wypisz repozytoria właściciela |
| [x gl repo export](#x-gl-repo-export) | Wyeksportuj dane CSV repozytorium |
| [x gl repo create](#x-gl-repo-create) | Utwórz repozytorium |
| [x gl repo edit](#x-gl-repo-edit) | Skonfiguruj repozytorium |
| [x gl repo cl](#x-gl-repo-cl) | Sklonuj repozytorium z Gitlaba |
| [x gl repo member](/pl/mod/gl/repo-member.md) | Zarządzanie członkami repozytorium |
| [x gl repo release](/pl/mod/gl/repo-release.md) | Zarządzanie wydaniami repozytorium |
| [x gl repo mr](/pl/mod/gl/repo-mr.md) | Zarządzanie żądaniami scalenia w repozytorium |
| [x gl repo hook](/pl/mod/gl/repo-hook.md) | Zarządzanie hookami repozytorium |
| [x gl repo rename](#x-gl-repo-rename) | Zmień nazwę repozytorium |
| [x gl repo apply](#x-gl-repo-apply) | Zarządzaj repozytorium za pomocą deklaracji konfiguracji |
| [x gl repo branch](/pl/mod/gl/repo-branch.md) | Zarządzanie gałęziami repozytorium |
| [x gl repo info](#x-gl-repo-info) | Pokaż szczegółowe informacje o repozytorium |
| [x gl repo rm](#x-gl-repo-rm) | Usuń repozytorium |
| [x gl repo tag](/pl/mod/gl/repo-tag.md) | Zarządzanie tagami repozytorium |
| [x gl repo label](/pl/mod/gl/repo-label.md) | Zarządzanie etykietami repozytorium |


### x gl repo ls

Wypisz repozytoria właściciela


- **Użycie**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka właściciela (domyślnie bieżący użytkownik) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--visibility` |  | widoczność repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--owned` | Należące do użytkownika |
| `--page` | strona docelowa |
| `--per_page` | liczba danych na stronę |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo export

Wyeksportuj dane CSV repozytorium


- **Użycie**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka użytkownika (domyślnie zalogowany użytkownik) |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--visibility` |  | widoczność repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--owned` | Należące do użytkownika |


### x gl repo create

Utwórz repozytorium


- **Przykłady**:

utwórz publiczne repozytorium &lt;repo_name&gt; dla bieżącego użytkownika

```sh
x gl repo create --visibility public <repo_name>
```

utwórz repozytorium &lt;repo_name&gt; dla grupy &lt;group_path&gt;

```sh
x gl repo create --group <group_path> <repo_name>
```

utwórz repozytorium &lt;repo_name&gt; dla grupy &lt;group_path&gt;

```sh
x gl repo create <group_path>/<repo_name>
```

- **Użycie**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa repozytorium |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | Pokaż poziom widoczności repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | ścieżka repozytorium |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | Przestrzeń nazw nowego repozytorium lub .id=ID przestrzeni nazw |
| `--default_branch` &lt;branch&gt; | Domyślna gałąź projektu |
| `--tag_list` &lt;tag1,tag2&gt; | Lista tagów projektu |
| `--description` &lt;str&gt; | Opis projektu |
| `--ci_config_path` &lt;path&gt; | Ścieżka do pliku konfiguracji CI |
| `--initialize_with_readme` &lt;path&gt; | Czy utworzyć repozytorium Git tylko z plikiem README.md |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo edit

Skonfiguruj repozytorium


- **Użycie**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--visibility` |  | Pokaż poziom widoczności repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | Lista tagów repozytorium |
| `--description` | Krótki opis repozytorium |
| `--default_branch` | Nazwa domyślnej gałęzi |
| `--name` | Nazwa repozytorium |
| `-p`, `--path` | Niestandardowa nazwa repozytorium dla repozytorium |
| `-ci_config_path` | Ścieżka do pliku konfiguracji CI |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo cl

Sklonuj repozytorium z Gitlaba


- **Użycie**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (domyślne ownerPath: bieżący użytkownik) |
| `#2` | katalog |


### x gl repo rename

Zmień nazwę repozytorium


- **Użycie**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nowa nazwa repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Ignoruj monit pytający o zmianę nazwy |


### x gl repo apply

Zarządzaj repozytorium za pomocą deklaracji konfiguracji


- **Użycie**:

```sh
x gl repo apply
```

### x gl repo info

Pokaż szczegółowe informacje o repozytorium


- **Użycie**:

```sh
x gl repo info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--license` | Dołącz dane licencji projektu |
| `--statistics` | Dołącz statystyki projektu. Dostępne tylko dla członków z rolą Zgłaszający lub wyższą |
| `--with_custom_attributes` | Dołącz niestandardowe atrybuty do odpowiedzi. (tylko administratorzy) |


### x gl repo rm

Usuń repozytorium


- **Użycie**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |
