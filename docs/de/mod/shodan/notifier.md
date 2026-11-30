---
url: /de/mod/shodan/notifier.md
---
# x shodan notifier

Benachrichtigungsverwaltung

## Beispiele

Benachrichtigungen mit interaktiver Benutzeroberfläche auflisten

```sh
x shodan notifier ls
```

Benachrichtigungen mit Terminal-Benutzeroberfläche auflisten

```sh
x shodan notifier ll
```

Standard-Benachrichtigung suchen

```sh
x shodan notifier info default
```

Benachrichtigung entfernen

```sh
x shodan notifier rm <notifier ID>
```

Alle verfügbaren Kontaktmethoden auflisten

```sh
x shodan notifier provider
```

Eine neue Benachrichtigung mit der Kontaktmethode E-Mail, der Beschreibung x-cmd und der Zieladresse x-cmd@x-cmd.com hinzufügen.

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | Benachrichtigungen mit interaktiver Benutzeroberfläche auflisten |
| [x shodan notifier ll](#x-shodan-notifier-ll) | Benachrichtigungen mit Terminal-Benutzeroberfläche auflisten |
| [x shodan notifier info](#x-shodan-notifier-info) | Verwaltungsinformationen anhand der ID suchen |
| [x shodan notifier rm](#x-shodan-notifier-rm) | Benachrichtigung entfernen |
| [x shodan notifier create](#x-shodan-notifier-create) | Benachrichtigung hinzufügen |
| [x shodan notifier edit](#x-shodan-notifier-edit) | Benachrichtigung bearbeiten |
| [x shodan notifier provider](#x-shodan-notifier-provider) | Alle verfügbaren Kontaktmethoden auflisten |


### x shodan notifier ls

Benachrichtigungen mit interaktiver Benutzeroberfläche auflisten


- **Verwendung**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

Benachrichtigungen mit Terminal-Benutzeroberfläche auflisten


- **Verwendung**:

```sh
x shodan notifier ll
```

### x shodan notifier info

Verwaltungsinformationen anhand der ID suchen


- **Verwendung**:

```sh
x shodan notifier info
```

### x shodan notifier rm

Benachrichtigung entfernen


- **Verwendung**:

```sh
x shodan notifier rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benachrichtigungs-ID |


### x shodan notifier create

Benachrichtigung hinzufügen


- **Verwendung**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | Benachrichtigungsmethode |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-d`, `--description` | Beschreibung |
| `--` | Kontaktadresse |


### x shodan notifier edit

Benachrichtigung bearbeiten


- **Verwendung**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

Alle verfügbaren Kontaktmethoden auflisten


- **Verwendung**:

```sh
x shodan notifier provider
```