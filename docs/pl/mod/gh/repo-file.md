---
url: /pl/mod/gh/repo-file.md
---
# x gh repo file

zarządzanie współpracownikami repozytorium

## Przykłady

wypisz zawartość katalogu głównego repozytorium

```sh
x gh repo file ls --repo <owner/repo>
```

wypisz zawartość wskazanego katalogu &lt;dir&gt; repozytorium

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

Prześlij lokalny plik &lt;base_file_path&gt; do &lt;target_file_path&gt; domyślnej gałęzi repozytorium github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | wypisz zawartość katalogu repozytorium |
| [x gh repo file tree](#x-gh-repo-file-tree) | wypisz drzewo zawartości katalogu repozytorium |
| [x gh repo file upload](#x-gh-repo-file-upload) | prześlij plik do repozytorium |
| [x gh repo file download](#x-gh-repo-file-download) | pobierz plik z repozytorium |


### x gh repo file ls

wypisz zawartość katalogu repozytorium



::: tip
Aby wypisać wszystkie pliki, możesz użyć polecenia `x gh repo file tree`
:::


- **Użycie**:

```sh
x gh repo file ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka katalogu repozytorium. Domyślnie jest to ścieżka główna |


### x gh repo file tree

wypisz drzewo zawartości katalogu repozytorium



::: tip
Przy użyciu parametru rekurencyjnego tablica drzewa jest ograniczona do 100 000 wpisów o maksymalnym rozmiarze 7 MB.
:::


- **Użycie**:

```sh
x gh repo file tree <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | SHA docelowego drzewa. Domyślnie jest to katalog główny repozytorium |


### x gh repo file upload

prześlij plik do repozytorium


- **Przykłady**:

Prześlij lokalny plik &lt;base_file_path&gt; do &lt;target_file_path&gt; domyślnej gałęzi repozytorium github &lt;owner/repo&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Użycie**:

```sh
x gh repo file upload <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka docelowego repozytorium dla przesyłania |


### x gh repo file download

pobierz plik z repozytorium


- **Użycie**:

```sh
x gh repo file download <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka docelowego pliku w repozytorium |
| `#2` | Pobierz do wskazanej lokalnej ścieżki pliku. (Opcjonalnie: bieżący katalog) |
