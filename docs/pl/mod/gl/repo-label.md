---
url: /pl/mod/gl/repo-label.md
---
# x gl repo label

Zarządzanie etykietami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | Wypisz etykiety repozytorium |
| [x gl repo label create](#x-gl-repo-label-create) | Utwórz etykietę repozytorium |
| [x gl repo label get](#x-gl-repo-label-get) | Pobierz pojedynczą etykietę |
| [x gl repo label rm](#x-gl-repo-label-rm) | Usuń etykietę |


### x gl repo label ls

Wypisz etykiety repozytorium


- **Użycie**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--with_counts` |  | Czy uwzględniać liczniki zgłoszeń i żądań scalenia |
| `--include_ancestor_groups` |  | Zwróć listę etykiet pasujących do kryteriów wyszukiwania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--search` | Słowo kluczowe, według którego filtrować etykiety |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo label create

Utwórz etykietę repozytorium


- **Użycie**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa etykiety |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--color` | Kolor etykiety podany w sześciocyfrowej notacji szesnastkowej z wiodącym znakiem # |
| `--description` | Opis etykiety |
| `--priority` | Priorytet etykiety. Musi być większy lub równy zero, albo null aby usunąć priorytet |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo label get

Pobierz pojedynczą etykietę


- **Użycie**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | Zwróć listę etykiet pasujących do kryteriów wyszukiwania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--label_id` | Identyfikator lub tytuł etykiety projektu |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo label rm

Usuń etykietę


- **Użycie**:

```sh
x gl repo label rm [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--label_id` | Identyfikator lub tytuł etykiety projektu |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |
