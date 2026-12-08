---
url: /pl/mod/gl/avatar.md
---
# x gl avatar

Zarządzanie książką adresową użytkowników

## Przykłady

Dodaj użytkownika &lt;user_id&gt; do książki adresowej bieżącej sesji
Użyj użytkownika &lt;user_id&gt; zapisanego w książce adresowej &lt;key&gt;, aby dodać go jako członka repozytorium


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | Wypisz wszystkie książki adresowe z bieżącej sesji |
| [x gl avatar add](#x-gl-avatar-add) | Dodaj lub edytuj klucz i wartość w książce adresowej |
| [x gl avatar get](#x-gl-avatar-get) | Pobierz wartość rekordu książki adresowej według klucza |


### x gl avatar ls

Wypisz wszystkie książki adresowe z bieżącej sesji


- **Użycie**:

```sh
x gl avatar ls
```

### x gl avatar add

Dodaj lub edytuj klucz i wartość w książce adresowej


- **Użycie**:

```sh
x gl avatar add|put <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
| `#2` | wartość książki adresowej |


### x gl avatar get

Pobierz wartość rekordu książki adresowej według klucza


- **Użycie**:

```sh
x gl avatar get <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | klucz książki adresowej |
