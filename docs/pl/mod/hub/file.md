---
url: /pl/mod/hub/file.md
---
# x hub file

Zarządzanie plikami — przesyłanie, pobieranie i przeglądanie plików w chmurze

## Przykłady

Wypisz wszystkie pliki w folderze &lt;path&gt; bieżącego użytkownika w chmurze

```sh
x hub file ls <path>
```

Wyświetl zawartość pliku &lt;path&gt; użytkownika &lt;username&gt; w chmurze

```sh
x hub file cat [<username>:]<path>
```

Przekonwertuj link https://example.com/example.txt na plik w chmurze me:demo

```sh
x hub file link https://example.com/example.txt demo
```

Prześlij lokalny plik &lt;local path&gt; do chmury &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | Wypisz wszystkie pliki lub katalogi we wskazanym folderze bieżącego użytkownika w chmurze, domyślnie jest to katalog główny |
| [x hub file ll](#x-hub-file-ll) | Wypisz wszystkie pliki lub katalogi we wskazanym folderze chmury bieżącego użytkownika i wyświetl rozszerzone metadane pliku w formie tabeli. |
| [x hub file cat](#x-hub-file-cat) | Wyświetl zawartość pliku w chmurze |
| [x hub file put](#x-hub-file-put) | Prześlij plik do chmury, domyślnie są to pliki prywatne |
| [x hub file get](#x-hub-file-get) | Pobierz pliki z chmury lokalnie, domyślnie do bieżącego katalogu |
| [x hub file link](#x-hub-file-link) | Przekonwertuj link url na plik w chmurze |
| [x hub file which](#x-hub-file-which) | Pobierz i wyświetl ścieżkę z lokalnej pamięci podręcznej, domyślna pamięć to 1 godzina |
| [x hub file rm](#x-hub-file-rm) | Usuń plik w chmurze |
| [x hub file update](#x-hub-file-update) | Aktualizowanie lokalnego pliku pamięci podręcznej. |


### x hub file ls

Wypisz wszystkie pliki lub katalogi we wskazanym folderze bieżącego użytkownika w chmurze, domyślnie jest to katalog główny


- **Przykłady**:

Wypisz wszystkie pliki lub katalogi w folderze &lt;path&gt; bieżącego użytkownika w chmurze

```sh
x hub file ls <path>
```

Rekursywnie wypisz wszystkie pliki lub katalogi w folderze &lt;path&gt; bieżącego użytkownika w chmurze i wyświetl rozszerzone metadane pliku w formie tabeli

```sh
x hub file ls -R -l <path>
```

Wypisz wszystkie pliki lub katalogi w katalogu głównym bieżącego użytkownika w chmurze i wyświetl rozszerzone metadane pliku w formie tabeli

```sh
x hub file ls -l
```

- **Użycie**:

```sh
x hub file ls <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Określ ścieżkę folderu |


### x hub file ll

Wypisz wszystkie pliki lub katalogi we wskazanym folderze chmury bieżącego użytkownika i wyświetl rozszerzone metadane pliku w formie tabeli.


- **Użycie**:

```sh
x hub file ll
```

### x hub file cat

Wyświetl zawartość pliku w chmurze


- **Użycie**:

```sh
x hub file cat <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku |


### x hub file put

Prześlij plik do chmury, domyślnie są to pliki prywatne


- **Przykłady**:

Prześlij lokalny plik example.txt do chmury me:example.txt i ustaw go jako plik publiczny

```sh
x hub file put --public example.txt
```

Prześlij lokalny plik example.txt do chmury me:demo/example.txt

```sh
x hub file put example.txt demo/
```

Prześlij lokalny plik example.txt do chmury me:demo

```sh
x hub file put example.txt demo
```

- **Użycie**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku lokalnego |
| `#2` | Ścieżka pliku w chmurze |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--force`, `-f` | Wymuśl wysłanie, nawet jeśli plik już istnieje |
| `--public` | Ustaw jako plik publiczny |


### x hub file get

Pobierz pliki z chmury lokalnie, domyślnie do bieżącego katalogu


- **Przykłady**:

Pobierz plik z chmury me:demo/example.txt do lokalnego pliku example.txt, gdy nie podano ścieżki lokalnej, domyślnie jest to bieżący katalog

```sh
x hub file download demo/example.txt
```

Pobierz plik z chmury me:demo/example.txt do lokalnego pliku example.txt

```sh
x hub file download demo/example.txt example.txt
```

Pobierz plik z chmury me:demo/example.txt do lokalnego pliku /tmp/example.txt, jeśli plik lokalny już istnieje, zostanie nadpisany

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Użycie**:

```sh
x hub file get|download <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku w chmurze |
| `#2` | Ścieżka pliku lokalnego |


### x hub file link

Przekonwertuj link url na plik w chmurze


- **Przykłady**:

Przekonwertuj link https://example.com/example.txt na plik w chmurze me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **Użycie**:

```sh
x hub file link <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Określ link url (obsługuje http/https)<br>`http://` &#124; `https://` |
| `#2` | Określ ścieżkę pliku w chmurze |


### x hub file which

Pobierz i wyświetl ścieżkę z lokalnej pamięci podręcznej, domyślna pamięć to 1 godzina


- **Użycie**:

```sh
x hub file which <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` |  |


### x hub file rm

Usuń plik w chmurze


- **Użycie**:

```sh
x hub file rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` |  |


### x hub file update

Aktualizowanie lokalnego pliku pamięci podręcznej.


- **Użycie**:

```sh
x hub file update <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa pliku wymagająca aktualizacji. |
