---
url: /pl/mod/gl/repo-release.md
---
# x gl repo release

Zarządzanie wydaniami repozytorium

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | Wypisz wydania repozytorium |
| [x gl repo release create](#x-gl-repo-release-create) | Utwórz wydanie repozytorium |
| [x gl repo release info](#x-gl-repo-release-info) | Pokaż szczegółowe informacje o repozytorium |
| [x gl repo release edit](#x-gl-repo-release-edit) | Edytuj informacje o wydaniu |
| [x gl repo release rm](#x-gl-repo-release-rm) | Usuń wydanie repozytorium |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | Zarządzanie załącznikami wydania |


### x gl repo release ls

Wypisz wydania repozytorium


- **Użycie**:

```sh
x gl repo release ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release create

Utwórz wydanie repozytorium


- **Przykłady**:

Tag, z którego tworzony jest release &lt;owner/repo&gt; v1.0.0

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **Użycie**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tag, z którego tworzone jest wydanie |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--ref` | Może to być SHA commita, inna nazwa tagu lub nazwa gałęzi |
| `--name` &lt;relese_name&gt; | Nazwa wydania (domyślnie tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | Opis wydania |
| `--milestones` &lt;str&gt; | Tytuł każdego kamienia milowego powiązanego z wydaniem |
| `--assets_links` &lt;JSON str (stdin -)&gt; | Obiekt json z odnośnikami do wstępnie zdefiniowanych zasobów |
| `--released_at` &lt;ISO 8601&gt; | Data, kiedy wydanie było gotowe (domyślnie bieżąca godzina) |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release info

Pokaż szczegółowe informacje o repozytorium


- **Użycie**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tag Git powiązany z wydaniem |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--include_html_description` | Jeśli ustawiono true, odpowiedź zawiera Markdown opisu wydania wyrenderowany w HTML |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release edit

Edytuj informacje o wydaniu


- **Użycie**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tag Git powiązany z wydaniem |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--name` | Nazwa wydania |
| `--description` | Opis wydania. Możesz użyć Markdown |
| `--milestones` | Tytuł każdego kamienia milowego do powiązania z wydaniem |
| `--released_at` | Data, kiedy wydanie było gotowe |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release rm

Usuń wydanie repozytorium


- **Użycie**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Tag Git powiązany z wydaniem |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |


### x gl repo release attachment

Zarządzanie załącznikami wydania


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | Wypisz odnośniki do załączników wydania repozytorium |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | Pokaż szczegółowe informacje o załączniku wydania |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | Utwórz odnośnik do wydania repozytorium |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | Edytuj informacje o odnośniku do załącznika wydania repozytorium |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | Usuń odnośnik do załącznika wydania repozytorium |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | Prześlij plik jako zasób i utwórz odnośnik do zasobu wydania |


### x gl repo release attachment ls

Wypisz odnośniki do załączników wydania repozytorium


- **Użycie**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tag_name` | Tag Git powiązany z wydaniem |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release attachment info

Pokaż szczegółowe informacje o załączniku wydania


- **Użycie**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator odnośnika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tag_name` | Tag Git powiązany z wydaniem |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release attachment create

Utwórz odnośnik do wydania repozytorium


- **Użycie**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tag_name` | Tag Git powiązany z wydaniem |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--name` | Nazwa odnośnika. Nazwy odnośników muszą być unikalne w wydaniu |
| `--url` | Adres URL odnośnika |
| `--filepath` | Opcjonalna ścieżka do bezpośredniego odnośnika do zasobu |
| `--link_type` | Typ odnośnika |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release attachment edit

Edytuj informacje o odnośniku do załącznika wydania repozytorium


- **Użycie**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator odnośnika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tag_name` | Tag Git powiązany z wydaniem |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--name` | Nazwa odnośnika. Nazwy odnośników muszą być unikalne w wydaniu |
| `--url` | Adres URL odnośnika |
| `--filepath` | Opcjonalna ścieżka do bezpośredniego odnośnika do zasobu |
| `--link_type` | Typ odnośnika |
| `--json`, `-j` | Wyświetl surowe dane JSON |


### x gl repo release attachment rm

Usuń odnośnik do załącznika wydania repozytorium


- **Użycie**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator odnośnika |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--tag_name` | Tag Git powiązany z wydaniem |
| `--yes`, `-y` | Ignoruj monit pytający o usunięcie |


### x gl repo release attachment upload

Prześlij plik jako zasób i utwórz odnośnik do zasobu wydania


- **Przykłady**:

Prześlij plik &lt;file_path&gt; jako załącznik tagu wydania &lt;tag&gt; repozytorium &lt;owner/repo&gt;

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **Użycie**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka docelowa przesyłanego pliku załącznika (stdin -) |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; lub .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | Tag Git powiązany z wydaniem |
| `--name` &lt;link_name&gt; | Nazwa odnośnika do załącznika (domyślnie nazwa pliku) |
| `--filepath` &lt;path&gt; | Opcjonalna ścieżka do bezpośredniego odnośnika do zasobu. (domyślnie: /filename) |
| `--link_type` &lt;type&gt; | Typ odnośnika |
