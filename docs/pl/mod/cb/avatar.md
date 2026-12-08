---
url: /pl/mod/cb/avatar.md
---
# x cb avatar

Zarządzanie książką adresową użytkowników

## Przykłady

Dodaj użytkownika &lt;user_path&gt; do książki adresowej bieżącej sesji

```sh
x cb avatar add <key> <user_path>
```

Użyj &lt;key&gt;, aby dodać jako współpracownika repozytorium użytkownika zapisanego w książce adresowej jako &lt;user_path&gt;

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | Wypisz wszystkie książki adresowe zapisu bieżącej sesji |
| [x cb avatar add](#x-cb-avatar-add) | Dodaj lub edytuj klucz i wartość w książce adresowej |
| [x cb avatar get](#x-cb-avatar-get) | Pobierz wartość rekordu książki adresowej według klucza |


### x cb avatar ls

Wypisz wszystkie książki adresowe zapisu bieżącej sesji


- **Użycie**:

```sh
x cb avatar ls
```

### x cb avatar add

Dodaj lub edytuj klucz i wartość w książce adresowej


- **Użycie**:

```sh
x cb avatar add|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
| `#2` | wartość książki adresowej |


### x cb avatar get

Pobierz wartość rekordu książki adresowej według klucza


- **Użycie**:

```sh
x cb avatar get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
