---
url: /pl/mod/gt/repo.md
---
# x gt repo

Zarządzanie repozytoriami

## Przykłady

Wyświetl repozytoria bieżącego użytkownika jako listę

```sh
x gt repo ll
```

Interaktywny interfejs do wyświetlania repozytoriów bieżącego użytkownika

```sh
x gt repo ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | Interaktywny interfejs do wyświetlania repozytoriów według właściciela |
| [x gt repo browse](#x-gt-repo-browse) | Otwórz repozytorium w przeglądarce internetowej |
| [x gt repo ll](#x-gt-repo-ll) | Wypisz repozytorium |
| [x gt repo create](#x-gt-repo-create) | Utwórz repozytorium |
| [x gt repo edit](#x-gt-repo-edit) | Edytuj konfigurację repozytorium |
| [x gt repo rename](#x-gt-repo-rename) | Zmień nazwę repozytorium |
| [x gt repo info](#x-gt-repo-info) | Pokaż szczegółowe informacje o repozytorium |
| [x gt repo rm](#x-gt-repo-rm) | Usuń repozytorium |
| [x gt repo clear](#x-gt-repo-clear) | Wyczyść repozytorium |
| [x gt repo cl](#x-gt-repo-cl) | Sklonuj repozytorium z Gitee |
| [x gt repo fork](#x-gt-repo-fork) | Sforkuj repozytorium z Gitee |
| [x gt repo apply](#x-gt-repo-apply) | Zarządzaj repozytorium przez konfigurację deklaratywną |
| [x gt repo collaborator](/pl/mod/gt/repo-collaborator.md) | zarządzanie członkami repozytorium |
| [x gt repo pr](/pl/mod/gt/repo-pr.md) | zarządzanie pull requestami repozytorium |
| [x gt repo issue](/pl/mod/gt/repo-issue.md) | zarządzanie issue repozytorium |
| [x gt repo tag](/pl/mod/gt/repo-tag.md) | zarządzanie tagami repozytorium |
| [x gt repo push](/pl/mod/gt/repo-push.md) | zarządzanie regułami push repozytorium |
| [x gt repo hook](/pl/mod/gt/repo-hook.md) | zarządzanie webhookami repozytorium |
| [x gt repo page](/pl/mod/gt/repo-page.md) | zarządzanie stronami repozytorium |
| [x gt repo commit](/pl/mod/gt/repo-commit.md) | zarządzanie commitami repozytorium |
| [x gt repo branch](/pl/mod/gt/repo-branch.md) | zarządzanie gałęziami repozytorium |
| [x gt repo release](/pl/mod/gt/repo-release.md) | zarządzanie wydaniami repozytorium |


### x gt repo ls

Interaktywny interfejs do wyświetlania repozytoriów według właściciela



`x gt repo ls` to skrót łączący wiele poleceń dla wygody użycia
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



Jeśli potrzebujesz więcej opcji sterowania, użyj ich bezpośrednio


- **Przykłady**:

Interaktywny interfejs do wyświetlania repozytoriów bieżącego użytkownika

```sh
x gt repo ls
```

Interaktywny interfejs do wyświetlania repozytoriów &lt;org_path&gt;

```sh
x gt repo ls <org_path>
```

- **Użycie**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (domyślny ownerPath: bieżący użytkownik) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |


### x gt repo browse

Otwórz repozytorium w przeglądarce internetowej



::: tip Zmienną środowiskową `BROWSER` można ustawić, aby otwierać w przeglądarce
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **Użycie**:

```sh
x gt repo browse|b <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


### x gt repo ll

Wypisz repozytoria według właściciela



`x gt repo ls` to skrót łączący wiele poleceń dla wygody użycia
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

Jeśli potrzebujesz więcej opcji sterowania lub użycia w skrypcie, użyj ich bezpośrednio


- **Przykłady**:

Wyświetl repozytoria bieżącego użytkownika jako listę

```sh
x gt repo ls
```

Wyświetl repozytoria &lt;org_path&gt; jako listę

```sh
x gt repo ls <org_path>
```

- **Użycie**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt; (domyślny ownerPath: bieżący użytkownik) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo create

Utwórz repozytorium



`x gt repo create` to skrót łączący wiele poleceń dla wygody użycia
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

Jeśli potrzebujesz więcej opcji sterowania lub użycia w skrypcie, użyj ich bezpośrednio


- **Przykłady**:

Utwórz repozytorium o nazwie &lt;repo_name&gt; dla bieżącego użytkownika

```sh
x gt repo create <repo_name>
```

Utwórz repozytorium o nazwie &lt;repo_name&gt; dla organizacji &lt;org_path&gt;

```sh
x gt repo create <org_path>/<repo_name>
```

- **Użycie**:

```sh
x gt repo create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--access` &lt;private,public&gt; | dostęp do repozytorium |
| `-p`, `--path` &lt;path&gt; | ścieżka repozytorium |
| `--description` &lt;desc&gt; | opis repozytorium |
| `--homepage` &lt;url&gt; | strona główna repozytorium |
| `--gitignore_template` &lt;template_name&gt; | szablon Git Ignore |
| `--license_template` &lt;license_name&gt; | szablon licencji |
| `--no_issue` | Zabron issue w repozytorium |
| `--no_wiki` | Zabron wiki w repozytorium |
| `--no_comment` | Zabron komentarzy w repozytorium |
| `--auto_init` | Zainicjuj repozytorium plikiem README |


### x gt repo edit

Edytuj konfigurację repozytorium


- **Przykłady**:

Zmień repozytorium x-cmd na prywatne

```sh
x gt repo edit --access private user/x-cmd
```

Zmień nazwę repozytorium „x-cmd” na „myrepo”

```sh
x gt repo edit --name myrepo user/x-cmd
```

Ustaw domyślną gałąź repozytorium x-cmd na „main” i wyłącz tworzenie issue

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **Użycie**:

```sh
x gt repo edit|ed [FLAGS] <#1>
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


### x gt repo rename

Zmień nazwę repozytorium


- **Użycie**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Zmiana nazwy repozytorium |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--yes`, `-y` | Zignoruj potwierdzenie zmiany nazwy |


### x gt repo info

Pokaż szczegółowe informacje o repozytorium


- **Użycie**:

```sh
x gt repo info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo rm

Usuń repozytorium


- **Użycie**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yes`, `-y` | Zignoruj potwierdzenie usunięcia |


### x gt repo clear

Wyczyść repozytorium


- **Użycie**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yes`, `-y` | Zignoruj potwierdzenie usunięcia |


### x gt repo cl

Sklonuj repozytorium z Gitee


- **Użycie**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `#2` | katalog |


### x gt repo fork

Sforkuj repozytorium z Gitee


- **Przykłady**:

Sforkuj repozytorium &lt;owner/repo&gt; do repozytoriów bieżącego użytkownika

```sh
x gt repo fork <owner/repo>
```

- **Użycie**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Repozytorium docelowe &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Sforkuj do organizacji |
| `-p`, `--path` &lt;path&gt; | ścieżka repozytorium po fork (domyślnie ścieżka repozytorium źródłowego) |
| `--name` &lt;name&gt; | nazwa repozytorium po fork (domyślnie nazwa repozytorium źródłowego) |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo apply

Zarządzaj repozytorium przez konfigurację deklaratywną


- **Przykłady**:

Użyj repo.yml do zarządzania repozytorium przez konfigurację deklaratywną

```sh
x gt repo apply ./repo.yml
```

Użyj repo.yml do zarządzania repozytorium przez konfigurację deklaratywną i nadaj użytkownikowi 'bot' z konfiguracji alias 'x-cmd-bot'

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

Użyj danych konfiguracji deklaratywnej ze standardowego wejścia do zarządzania repozytorium

```sh
cat ./repo.yml | x gt repo apply -
```

- **Użycie**:

```sh
x gt repo apply <#1> <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka pliku deklaracji (yml, json), stdin '-' |
| `#n` | lista nazw aliasów |
