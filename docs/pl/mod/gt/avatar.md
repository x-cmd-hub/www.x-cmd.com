---
url: /pl/mod/gt/avatar.md
---
# x gt avatar

Zarządzanie książką adresową użytkownika

## Przykłady

Dodaj użytkownika &lt;user_path&gt; do książki adresowej bieżącej sesji
Użyj &lt;key&gt; zapisanego w książce adresowej &lt;user_path&gt;, aby dodać użytkownika jako współpracownika repozytorium


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | Wypisz wszystkie książki adresowe bieżącej sesji |
| [x gt avatar add](#x-gt-avatar-add) | Dodaj lub edytuj klucz i wartość w książce adresowej |
| [x gt avatar get](#x-gt-avatar-get) | Pobierz wartość wpisu książki adresowej według klucza |


### x gt avatar ls

Wypisz wszystkie książki adresowe bieżącej sesji


- **Użycie**:

```sh
x gt avatar ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--raw` | Format wyjścia jako klucz=wartość |


### x gt avatar add

Dodaj lub edytuj klucz i wartość w książce adresowej


- **Użycie**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz książki adresowej |
| `#2` | Wartość książki adresowej |


### x gt avatar get

Pobierz wartość wpisu książki adresowej według klucza


- **Użycie**:

```sh
x gt avatar get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Klucz książki adresowej |
