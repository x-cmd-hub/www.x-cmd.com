---
url: /pl/mod/fjo/avatar.md
---
# x fjo avatar

Zarządzanie książką adresową użytkownika

## Przykłady

Dodaj użytkownika &lt;user_path&gt; do książki adresowej bieżącej sesji

```sh
x fjo avatar add <key> <user_path>
```

Użyj &lt;key&gt; zapisanej w książce adresowej &lt;user_path&gt;, aby dodać użytkownika jako współpracownika repozytorium

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | Wypisz wszystkie książki adresowe zapisu bieżącej sesji |
| [x fjo avatar add](#x-fjo-avatar-add) | Dodaj lub edytuj klucz i wartość w książce adresowej |
| [x fjo avatar get](#x-fjo-avatar-get) | Pobierz wartość rekordu książki adresowej według klucza |


### x fjo avatar ls

Wypisz wszystkie książki adresowe zapisu bieżącej sesji


- **Użycie**:

```sh
x fjo avatar ls
```

### x fjo avatar add

Dodaj lub edytuj klucz i wartość w książce adresowej


- **Użycie**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
| `#2` | wartość książki adresowej |


### x fjo avatar get

Pobierz wartość rekordu książki adresowej według klucza


- **Użycie**:

```sh
x fjo avatar get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
