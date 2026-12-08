---
url: /pl/mod/gt/repo-branch.md
---
# x gt repo branch

zarządzanie gałęziami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | Wypisz gałęzie repozytorium |
| [x gt repo branch info](#x-gt-repo-branch-info) | Pokaż szczegółowe informacje o gałęzi |
| [x gt repo branch create](#x-gt-repo-branch-create) | Utwórz gałąź repozytorium |
| [x gt repo branch default](#x-gt-repo-branch-default) | Ustaw domyślną gałąź repozytorium |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | zarządzanie chronionymi gałęziami repozytorium |


### x gt repo branch ls

Wypisz gałęzie repozytorium


- **Użycie**:

```sh
x gt repo branch ls [FLAGS]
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


### x gt repo branch info

Pokaż szczegółowe informacje o gałęzi


- **Użycie**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo branch create

Utwórz gałąź repozytorium


- **Użycie**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--refs` &lt;branch&gt; | nazwa gałęzi wyjściowej |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo branch default

Ustaw domyślną gałąź repozytorium


- **Użycie**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo branch protection

zarządzanie chronionymi gałęziami repozytorium


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | Ustaw strategię chronionych gałęzi repozytorium |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | Edytuj strategię chronionych gałęzi repozytorium |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | Usuń strategię chronionych gałęzi repozytorium |


### x gt repo branch protection set

Ustaw strategię chronionych gałęzi repozytorium


- **Użycie**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |


### x gt repo branch protection edit

Edytuj strategię chronionych gałęzi repozytorium


- **Użycie**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi docelowej lub symbol wieloznaczny |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista nazw zezwalających na push |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista nazw zezwalających na scalanie |
| `--new_wildcard` &lt;wildcard&gt; | zaktualizuj nowy symbol wieloznaczny |


### x gt repo branch protection unset

Usuń strategię chronionych gałęzi repozytorium


- **Użycie**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa gałęzi docelowej lub symbol wieloznaczny |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
