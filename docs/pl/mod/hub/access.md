---
url: /pl/mod/hub/access.md
---
# x hub access

Kontrola dostępu — ustaw pliki jako publiczne lub przyznaj dostęp wybranym użytkownikom

## Przykłady

Ustaw plik w chmurze jako publicznie dostępny

```sh
x hub access set --public <path>
```

Przyznaj użytkownikowi dostęp do pliku w chmurze

```sh
x hub access set --user <username> <path>
```

Przyznaj dostęp do pliku w chmurze wielu użytkownikom (oddzielone przecinkami)

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

Usuń cały dostęp do pliku dla właścicieli innych niż właściciel

```sh
x hub access unset <path>
```

Cofnij dostęp określonemu użytkownikowi

```sh
x hub access unset --user <username> <path>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | Ustaw uprawnienia dostępu do pliku (publiczny lub dla określonych użytkowników) |
| [x hub access unset](#x-hub-access-unset) | Cofnij dostęp; bez --user usuwa wszystkich nie-właścicieli, z --user usuwa określonych użytkowników |


### x hub access set

Ustaw uprawnienia dostępu do pliku (publiczny lub dla określonych użytkowników)


- **Użycie**:

```sh
x hub access set <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku w chmurze |


### x hub access unset

Cofnij dostęp; bez --user usuwa wszystkich nie-właścicieli, z --user usuwa określonych użytkowników


- **Użycie**:

```sh
x hub access unset <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` |  |
