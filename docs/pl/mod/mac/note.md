---
url: /pl/mod/mac/note.md
---
# x mac note

Interfejs wiersza poleceń dla Apple Notes


::: tip
Jeśli przy pierwszym uruchomieniu wystąpią problemy z uprawnieniami, przejdź do [Ustawienia systemowe] &gt; [Prywatność i bezpieczeństwo] &gt; [Automatyzacja] i zezwól aplikacji terminala (np. Terminal, iTerm, x, Alfred) na dostęp do aplikacji Notatki.
:::


## Przykłady

Dodaj notatkę o nazwie note1

```sh
x mac note add note1
```

Otwórz notatkę o nazwie note1

```sh
x mac note open note1
```

Usuń notatkę o nazwie note1

```sh
x mac note rm note1
```

Wypisz wszystkie notatki Apple Notes

```sh
x mac note ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Wypisz wszystkie notatki Apple Notes |
| [x mac note get](#x-mac-note-get) | Pobierz szczegółowe informacje o konkretnej notatce |
| [x mac note open](#x-mac-note-open) | Otwórz notatkę według nazwy |
| [x mac note open_new](#x-mac-note-open-new) | Otwórz nową pustą notatkę |
| [x mac note add](#x-mac-note-add) | Dodaj nową notatkę |
| [x mac note add_folder](#x-mac-note-add-folder) | Dodaj nowy folder |
| [x mac note rm](#x-mac-note-rm) | Usuń notatkę według nazwy |
| [x mac note rm_folder](#x-mac-note-rm-folder) | Usuń folder według nazwy |


### x mac note ls

Wypisz wszystkie notatki Apple Notes


- **Użycie**:

```sh
x mac note ls
```

### x mac note get

Pobierz szczegółowe informacje o konkretnej notatce


- **Przykłady**:

Pobierz szczegółowe informacje o notatce o tytule "note1"

```sh
x mac re get "note1"
```

- **Użycie**:

```sh
x mac note get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | tytuł notatki |


### x mac note open

Otwórz notatkę według nazwy


- **Przykłady**:

Otwórz notatkę o nazwie note1

```sh
x mac note open note1
```

- **Użycie**:

```sh
x mac note open|open_note <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa notatki |


### x mac note open_new

Otwórz nową pustą notatkę


- **Użycie**:

```sh
x mac note open_new
```

### x mac note add

Dodaj nową notatkę


- **Przykłady**:

Dodaj notatkę o nazwie note1

```sh
x mac note add note1
```

Dodaj notatkę note1 do folderu x-cmd

```sh
x mac note add x-cmd note1
```

Dodaj notatkę note1 do podfolderu mac w folderze x-cmd

```sh
x mac note add x-cmd mac note1
```

- **Użycie**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa folderu nadrzędnego |
| `#2` | nazwa folderu podrzędnego |
| `#3` | nazwa notatki |


### x mac note add_folder

Dodaj nowy folder


- **Przykłady**:

Dodaj folder o nazwie x-cmd

```sh
x mac note add_folder x-cmd
```

Dodaj podfolder o nazwie mac do folderu x-cmd

```sh
x mac note add_folder x-cmd mac
```

- **Użycie**:

```sh
x mac note add_folder <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa folderu |
| `#2` | nazwa folderu podrzędnego |


### x mac note rm

Usuń notatkę według nazwy


- **Przykłady**:

Usuń notatkę o nazwie note1

```sh
x mac note rm note1
```

Usuń notatkę o nazwie "note1" z folderu x-cmd

```sh
x mac note rm x-cmd note1
```

Usuń notatkę note1 znajdującą się w podfolderze mac folderu x-cmd

```sh
x mac note rm x-cmd mac note1
```

- **Użycie**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa folderu nadrzędnego |
| `#2` | nazwa folderu podrzędnego |
| `#3` | nazwa notatki |


### x mac note rm_folder

Usuń folder według nazwy


- **Przykłady**:

Usuń folder x-cmd

```sh
x mac note rm_folder x-cmd
```

Usuń podfolder mac w folderze x-cmd

```sh
x mac note rm_folder x-cmd mac
```

- **Użycie**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa folderu |
| `#2` | nazwa folderu podrzędnego |
