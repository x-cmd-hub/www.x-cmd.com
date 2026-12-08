---
url: /pl/mod/shodan/notifier.md
---
# x shodan notifier

Zarządzanie powiadomieniami

## Przykłady

Wymien powiadomienia z interaktywnym interfejsem użytkownika

```sh
x shodan notifier ls
```

Wymien powiadomienia z interfejsem terminala

```sh
x shodan notifier ll
```

Znajdź domyślne powiadomienie

```sh
x shodan notifier info default
```

Usuń powiadomienie

```sh
x shodan notifier rm <notifier ID>
```

Wymień wszystkie dostępne metody kontaktu

```sh
x shodan notifier provider
```

Dodaj nowe powiadomienie z metodą kontaktu e-mail, opisem x-cmd i wysyłką na adres e-mail x-cmd@x-cmd.com.

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | Wymien powiadomienia z interaktywnym interfejsem użytkownika |
| [x shodan notifier ll](#x-shodan-notifier-ll) | Wymien powiadomienia z interfejsem terminala |
| [x shodan notifier info](#x-shodan-notifier-info) | Znajdź informacje o zarządzaniu na podstawie ID |
| [x shodan notifier rm](#x-shodan-notifier-rm) | Usuń powiadomienie |
| [x shodan notifier create](#x-shodan-notifier-create) | Dodaj powiadomienie |
| [x shodan notifier edit](#x-shodan-notifier-edit) | Edytuj powiadomienie |
| [x shodan notifier provider](#x-shodan-notifier-provider) | Wymień wszystkie dostępne metody kontaktu |


### x shodan notifier ls

Wymien powiadomienia z interaktywnym interfejsem użytkownika


- **Użycie**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

Wymien powiadomienia z interfejsem terminala


- **Użycie**:

```sh
x shodan notifier ll
```

### x shodan notifier info

Znajdź informacje o zarządzaniu na podstawie ID


- **Użycie**:

```sh
x shodan notifier info
```

### x shodan notifier rm

Usuń powiadomienie


- **Użycie**:

```sh
x shodan notifier rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ID powiadomienia |


### x shodan notifier create

Dodaj powiadomienie


- **Użycie**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | Sposób powiadamiania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `-d`, `--description` | opis |
| `--` | Adres kontaktowy |


### x shodan notifier edit

Edytuj powiadomienie


- **Użycie**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

Wymień wszystkie dostępne metody kontaktu


- **Użycie**:

```sh
x shodan notifier provider
```