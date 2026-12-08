---
url: /pl/mod/gh/repo.md
---
# x gh repo

zarządzanie repozytoriami

## Przykłady

Wyświetla repozytoria bieżącego użytkownika jako listę

```sh
x gh repo ls
```

Interaktywny UI pokazuje repozytoria bieżącego użytkownika

```sh
x gh repo app
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | Interaktywny UI pokazuje repozytoria według właściciela |
| [x gh repo ll](#x-gh-repo-ll) | wypisz repozytoria według właściciela |
| [x gh repo info](#x-gh-repo-info) | pokaż szczegółowe informacje o repozytorium |
| [x gh repo create](#x-gh-repo-create) | utwórz repozytorium |
| [x gh repo edit](#x-gh-repo-edit) | edytuj konfigurację repozytorium |
| [x gh repo rename](#x-gh-repo-rename) | Zmień nazwę repozytorium |
| [x gh repo rm](#x-gh-repo-rm) | usuń repozytorium |
| [x gh repo browse](#x-gh-repo-browse) | Otwórz repozytorium w przeglądarce internetowej |
| [x gh repo cl](#x-gh-repo-cl) | Sklonuj repozytorium z GitHuba |
| [x gh repo fork](#x-gh-repo-fork) | Sforkuj repozytorium z GitHuba |
| [x gh repo download](#x-gh-repo-download) | Pobierz archiwum repozytorium z GitHuba |
| [x gh repo apply](#x-gh-repo-apply) | Zarządzaj repozytorium za pomocą konfiguracji deklaracyjnej |
| [x gh repo team](#x-gh-repo-team) | wypisz zespoły repozytorium |
| [x gh repo collaborator](/pl/mod/gh/repo-collaborator.md) | zarządzanie współpracownikami repozytorium |
| [x gh repo file](/pl/mod/gh/repo-file.md) | zarządzanie współpracownikami repozytorium |
| [x gh repo pr](/pl/mod/gh/repo-pr.md) | zarządzanie pull requestami repozytorium |
| [x gh repo hook](/pl/mod/gh/repo-hook.md) | zarządzanie webhookami repozytorium |
| [x gh repo branch](/pl/mod/gh/repo-branch.md) | zarządzanie gałęziami repozytorium |
| [x gh repo tag](/pl/mod/gh/repo-tag.md) | zarządzanie tagami repozytorium |
| [x gh repo release](/pl/mod/gh/repo-release.md) | zarządzanie wydaniami repozytorium |
| [x gh repo label](/pl/mod/gh/repo-label.md) | zarządzanie etykietami issue repozytorium |
| [x gh repo topic](/pl/mod/gh/repo-topic.md) | zarządzanie tematami repozytorium |


### x gh repo ls

Interaktywny UI pokazuje repozytoria według właściciela



`x gh repo ls` to zbiorcze polecenie łączące wiele poleceń dla wygodnego użycia
* `x gh user repo ls`
* `x gh org repo ls`



Jeśli potrzebujesz większej kontroli, użyj ich


- **Przykłady**:

Interaktywny UI pokazuje repozytoria bieżącego użytkownika

```sh
x gh repo ls
```

Interaktywny UI pokazuje repozytoria &lt;org_path&gt;

```sh
x gh repo ls <org_path>
```

Wypisz wszystkie bieżące publiczne repozytoria z UI interaktywnym

```sh
x gh repo ls --type public
```

Wypisz wszystkie bieżące publiczne repozytorium posortowane według daty utworzenia z UI interaktywnym

```sh
x gh repo ls --type public --sort created
```

- **Użycie**:

```sh
x gh repo ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka właściciela |


### x gh repo ll

Wypisz repozytoria według właściciela



`x gh repo ll` to zbiorcze polecenie łączące wiele poleceń dla wygodnego użycia
* `x gh user repo ll`
* `x gh org repo ll`

Jeśli potrzebujesz większej kontroli lub użycia w skryptach, użyj ich


- **Przykłady**:

Wyświetla repozytoria bieżącego użytkownika jako listę

```sh
x gh repo ll
```

Wyświetla repozytoria &lt;org_path&gt; jako listę

```sh
x gh repo ll <org_path>
```

Wypisz wszystkie bieżące publiczne repozytoria tabelą w terminalu

```sh
x gh repo ll --type public
```

Wypisz wszystkie bieżące publiczne repozytorium posortowane według daty utworzenia tabelą w terminalu

```sh
x gh repo ll --type public --sort created
```

- **Użycie**:

```sh
x gh repo ll <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka właściciela |


### x gh repo info

pokaż szczegółowe informacje o repozytorium


- **Przykłady**:

Wyświetl informacje o repozytorium x-cmd

```sh
x gh repo info x-cmd/x-cmd
```

- **Użycie**:

```sh
x gh repo info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

Utwórz repozytorium



`x gh repo create` to zbiorcze polecenie łączące wiele poleceń dla wygodnego użycia
* `x gh user repo create`
* `x gh org repo create`

Jeśli potrzebujesz większej kontroli lub użycia w skryptach, użyj ich


- **Przykłady**:

Tworzy publiczne repozytorium o nazwie x-cmd

```sh
x gh repo create --access public x-cmd
```

Tworzy repozytorium GitHub o nazwie "x-cmd" z licencją BSD-2-Clause i opisem "it is my repo"

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **Użycie**:

```sh
x gh repo create <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

edytuj konfigurację repozytorium


- **Przykłady**:

Zmienia repozytorium x-cmd na prywatne

```sh
x gh repo edit --access private user/x-cmd
```

Zmienia nazwę repozytorium "x-cmd" na "myrepo"

```sh
x gh repo edit --name myrepo user/x-cmd
```

Zmienia domyślną gałąź repozytorium x-cmd na 'main' i wyłącza tworzenie issue

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **Użycie**:

```sh
x gh repo edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | '&lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt;' |


### x gh repo rename

Zmień nazwę repozytorium


- **Przykłady**:

zmień nazwę repozytorium &lt;owner&gt;/&lt;old_name&gt; =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **Użycie**:

```sh
x gh repo rename <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Zmiana nazwy repozytorium |


### x gh repo rm

usuń repozytorium


- **Przykłady**:

Usuwa repozytorium &lt;owner&gt;/&lt;repo&gt;

```sh
x gh repo rm <owner>/<repo>
```

- **Użycie**:

```sh
x gh repo rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

Otwórz repozytorium w przeglądarce internetowej


- **Użycie**:

```sh
x gh repo browse|b <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

Sklonuj repozytorium z GitHuba


- **Użycie**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | katalog |


### x gh repo fork

Sforkuj repozytorium z GitHuba


- **Przykłady**:

Sforkuje repozytorium &lt;owner/repo&gt; do repozytoriów bieżącego użytkownika

```sh
x gh repo fork <owner/repo>
```

- **Użycie**:

```sh
x gh repo fork <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Docelowe repozytorium &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

Pobierz archiwum repozytorium z GitHuba


- **Przykłady**:

Pobiera archiwum tarball domyślnej gałęzi repozytorium &lt;owner&gt;/&lt;repo&gt; do bieżącego katalogu

```sh
x gh repo download <owner>/<repo>
```

Pobiera archiwum zipball wskazanego refu &lt;commit SHA&#124;branch&#124;tag&gt; repozytorium &lt;owner&gt;/&lt;repo&gt; do bieżącego katalogu

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

Pobiera repozytorium &lt;owner&gt;/&lt;repo&gt; i rozpakowuje pliki archiwum do ścieżki katalogu &lt;dir&gt;

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **Użycie**:

```sh
x gh repo download <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (domyślna gałąź) lub &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | ścieżka pliku archiwum .tar.gz lub .zip, albo rozpakowanie archiwum do ścieżki katalogu |


### x gh repo apply

Zarządzaj repozytorium za pomocą konfiguracji deklaracyjnej


- **Przykłady**:

Użyj konfiguracji deklaracyjnej repo.yml do zarządzania repozytorium

```sh
x gh repo apply ./repo.yml
```

Używa konfiguracji deklaracyjnej repo.yml do zarządzania repozytorium i zastępuje alias użytkownika 'bot' przez 'x-cmd-bot'

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

Używa danych konfiguracyjnych ze standardowego wejścia do deklaratywnego zarządzania repozytorium

```sh
cat ./repo.yml | x gh repo apply -
```

- **Użycie**:

```sh
x gh repo apply <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka pliku deklaracji (yml, json), stdin '-' |
| `#n` | lista podmian aliasów |


### x gh repo team

wypisz zespoły repozytorium


- **Użycie**:

```sh
x gh repo team
```