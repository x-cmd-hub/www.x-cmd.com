---
url: /pl/mod/gl/repo-tag.md
---
# x gl repo tag

Zarządzanie tagami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | Wypisz tagi repozytorium |
| [x gl repo tag info](#x-gl-repo-tag-info) | Pokaż informacje o tagu repozytorium |
| [x gl repo tag create](#x-gl-repo-tag-create) | Utwórz tag repozytorium |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | Usuń tag repozytorium |


### x gl repo tag ls

Wypisz tagi repozytorium


- **Użycie**:

```sh
x gl repo tag ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--order_by` | Zwróć tagi posortowane według nazwy lub według pól aktualizacji. Domyślnie updated |
| `--sort` | Zwróć tagi posortowane rosnąco lub malejąco. Domyślnie desc |
| `--include_html_description` | Zwróć listę tagów pasujących do kryteriów wyszukiwania |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo tag info

Pokaż informacje o tagu repozytorium


- **Użycie**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa etykiety |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo tag create

Utwórz tag repozytorium


- **Użycie**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa etykiety |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--ref` | Utwórz tag używając SHA commita, innej nazwy tagu lub nazwy gałęzi |
| `--message` | Tworzy tag z adnotacją |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo tag rm

Usuń tag repozytorium


- **Użycie**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa etykiety |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |
