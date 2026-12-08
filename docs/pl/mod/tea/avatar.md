---
url: /pl/mod/tea/avatar.md
---
# x tea avatar

zarządzanie książką adresową użytkowników

## Przykłady

Dodaj użytkownika &lt;user_path&gt; do książki adresowej bieżącej sesji

```sh
x tea avatar add <key> <user_path>
```

Użyj &lt;key&gt; zapisanego w książce adresowej &lt;user_path&gt;, aby dodać użytkownika jako współpracownika repozytorium

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | Wypisz wszystkie książki adresowe zapisu bieżącej sesji |
| [x tea avatar add](#x-tea-avatar-add) | Dodaj lub edytuj klucz i wartość w książce adresowej |
| [x tea avatar get](#x-tea-avatar-get) | Pobierz wartość rekordu książki adresowej według klucza |


### x tea avatar ls

Wypisz wszystkie książki adresowe zapisu bieżącej sesji


- **Użycie**:

```sh
x tea avatar ls
```

### x tea avatar add

Dodaj lub edytuj klucz i wartość w książce adresowej


- **Użycie**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
| `#2` | wartość książki adresowej |


### x tea avatar get

Pobierz wartość rekordu książki adresowej według klucza


- **Użycie**:

```sh
x tea avatar get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
