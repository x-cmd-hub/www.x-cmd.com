---
url: /pl/mod/gh/avatar.md
---
# x gh avatar

zarządzanie książką adresową użytkowników

## Przykłady

Dodaj użytkownika &lt;user_path&gt; do książki adresowej bieżącej sesji
Użyj &lt;key&gt; zapisanego w książce adresowej &lt;user_path&gt;, aby dodać użytkownika jako współpracownika repozytorium


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | Wypisz wszystkie książki adresowe zapisane w bieżącej sesji |
| [x gh avatar add](#x-gh-avatar-add) | Dodaj lub edytuj klucz i wartość w książce adresowej |
| [x gh avatar get](#x-gh-avatar-get) | Pobierz wartość rekordu książki adresowej na podstawie klucza |


### x gh avatar ls

Wypisz wszystkie książki adresowe zapisane w bieżącej sesji


- **Użycie**:

```sh
x gh avatar ls
```

### x gh avatar add

Dodaj lub edytuj klucz i wartość w książce adresowej


- **Użycie**:

```sh
x gh avatar add|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
| `#2` | wartość książki adresowej |


### x gh avatar get

Pobierz wartość rekordu książki adresowej na podstawie klucza


- **Użycie**:

```sh
x gh avatar get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
