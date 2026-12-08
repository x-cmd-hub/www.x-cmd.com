---
url: /pl/mod/gt/repo-tag.md
---
# x gt repo tag

zarządzanie tagami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | Wypisz tagi repozytorium |
| [x gt repo tag create](#x-gt-repo-tag-create) | Utwórz tag repozytorium |


### x gt repo tag ls

Wypisz tagi repozytorium


- **Użycie**:

```sh
x gt repo tag ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |
| `--csv` | wyjście danych csv |
| `--yml` | wyjście danych yml |


### x gt repo tag create

Utwórz tag repozytorium


- **Użycie**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tworzonego tagu |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | nazwa gałęzi początkowej |
| `--message` &lt;tag_msg&gt; | wiadomość tagu |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ścieżka_właściciela&gt;/&lt;ścieżka_repozytorium&gt; |
| `--json`, `-j` | wyjście surowych danych JSON |
