---
url: /pl/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

zarządzanie członkami repozytorium

## Przykłady

Wypisz członków repozytorium &lt;owner&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | Interaktywny interfejs do wyświetlania repozytoriów członków |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | Wypisz członków repozytorium |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | Dodaj członka repozytorium |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | Edytuj rolę członka repozytorium |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | Usuń członka repozytorium |


### x gt repo collaborator ls

Interaktywny interfejs do wyświetlania repozytoriów członków


- **Przykłady**:

Interaktywny interfejs do wyświetlania członków bieżącego repozytorium

```sh
x gt repo collaborator ls --repo <repo>
```

Interaktywny interfejs do wyświetlania członków repozytorium organizacji &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Użycie**:

```sh
x gt repo collaborator ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x gt repo collaborator ll

Wypisz członków repozytorium


- **Przykłady**:

Wypisz członków repozytorium bieżącego użytkownika

```sh
x gt repo collaborator ls --repo <repo>
```

Wypisz członków repozytorium organizacji &lt;org_path&gt;/&lt;repo&gt;

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **Użycie**:

```sh
x gt repo collaborator ll [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--page` &lt;num&gt; | strona docelowa |
| `--per_page` &lt;num&gt; | liczba danych na stronę |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x gt repo collaborator add

Dodaj członka repozytorium


- **Przykłady**:

Dodaj &lt;user&gt; jako członka &lt;org&gt;/&lt;repo&gt; z uprawnieniem push

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--permission`, `-p` | uprawnienia członka |
| `--repo`, `-r` | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo collaborator edit

Edytuj rolę członka repozytorium



::: danger
Ograniczenie interfejsu Gitee uniemożliwia edycję osobistych uprawnień
:::


- **Przykłady**:

Ustaw uprawnienie członka &lt;user&gt; w &lt;org&gt;/&lt;repo&gt; na push

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Użycie**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | uprawnienia członka |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo collaborator rm

Usuń członka repozytorium


- **Użycie**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka logowania użytkownika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--yes`, `-y` | Zignoruj potwierdzenie usunięcia |
