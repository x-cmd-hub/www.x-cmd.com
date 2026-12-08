---
url: /pl/mod/hub/share.md
---
# x hub share

Zarządzanie linkami udostępniania plików w chmurze (domyślnie: utwórz).

Gdy nazwa pliku kończy się na .zip, backend automatycznie rozpakowuje go do udostępnienia wielu plików; w przeciwnym razie tworzone jest udostępnienie pojedynczego pliku.

## Przykłady

Utwórz trwały link udostępniania dla pliku w chmurze me:demo/example.txt

```sh
x hub share demo/example.txt
```

Utwórz link udostępniania ważny 1 godzinę dla pliku w chmurze me:demo/example.txt

```sh
x hub share --expires 3600 demo/example.txt
```

Utwórz chroniony hasłem link udostępniania dla pliku w chmurze me:demo/example.txt

```sh
x hub share --password <password> demo/example.txt
```

Prześlij bezpośrednio plik lokalny ./local.txt, aby utworzyć udostępnienie (nie trafi do biblioteki plików w chmurze)

```sh
x hub share --file ./local.txt
```

Prześlij bezpośrednio lokalny obraz, używając album/photo.jpg jako ścieżki wyświetlania w adresie URL

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

Utwórz link udostępniania wielu plików dla pliku zip w chmurze (backend automatycznie rozpakowuje go na podstawie rozszerzenia .zip)

```sh
x hub share <path/to/archive.zip>
```

Prześlij bezpośrednio plik lokalny site.zip i automatycznie rozpakuj go, aby utworzyć link udostępniania wielu plików

```sh
x hub share --file ./site.zip
```

Prześlij bezpośrednio plik zip, ustaw main.html jako plik wejściowy i wymuś nadpisanie istniejącego folderu o tej samej nazwie

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Użycie

```sh
x hub share [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku w chmurze (tryb referencyjny) |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | Wypisz wszystkie linki udostępniania |
| [x hub share rm](#x-hub-share-rm) | Usuń link udostępniania |
| [x hub share update](#x-hub-share-update) | Zaktualizuj ustawienia linku udostępniania |


### x hub share ls

Wypisz wszystkie linki udostępniania


- **Przykłady**:

Wypisz wszystkie linki udostępniania

```sh
x hub share ls
```

Wypisz wszystkie linki udostępniania w formacie JSON

```sh
x hub share ls --json
```

Wypisz linki udostępniania w określonej przestrzeni

```sh
x hub share ls --space <name>
```

- **Użycie**:

```sh
x hub share ls
```

### x hub share rm

Usuń link udostępniania


- **Przykłady**:

Usuń link udostępniania &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **Użycie**:

```sh
x hub share rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator pliku |


### x hub share update

Zaktualizuj ustawienia linku udostępniania


- **Przykłady**:

Ustaw, aby link &lt;fileId&gt; wymagał logowania

```sh
x hub share update --require-login <fileId>
```

Zresetuj wygaśnięcie linku &lt;fileId&gt; do 1 godziny

```sh
x hub share update --expires 3600 <fileId>
```

Ustaw hasło dostępu dla linku udostępniania &lt;fileId&gt;

```sh
x hub share update --password <password> <fileId>
```

Usuń hasło dostępu z linku udostępniania &lt;fileId&gt;

```sh
x hub share update --remove-password <fileId>
```

- **Użycie**:

```sh
x hub share update <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator pliku |
