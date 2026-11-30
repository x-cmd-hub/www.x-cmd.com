---
url: /de/mod/mac/re.md
---
# x mac re

Eine Kommandozeilenschnittstelle zum Verwalten von Apple-Erinnerungen


::: tip
Wenn beim ersten Start Berechtigungsprobleme auftreten, öffnen Sie [Systemeinstellungen] &gt; [Datenschutz & Sicherheit] &gt; [Automatisierung] und erlauben Sie Ihrer Terminal-App (z. B. Terminal, iTerm, x, Alfred) den Zugriff auf die Erinnerungen-App.
:::


## Beispiele

Eine Erinnerung mit dem Titel "Buy milk" am 25. Juni 2025 um 18:00 Uhr hinzufügen

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

Die Erinnerung mit dem Titel "Buy milk" als erledigt markieren

```sh
x mac re comp "Buy milk"
```

Die Erinnerung "Buy milk" auf "Buy milk,egg" aktualisieren und die Zeit auf den 25. Juni 2025 um 19:00 Uhr ändern

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

Alle Erinnerungen auflisten

```sh
x mac re ls
```

Die detaillierten Informationen für die Erinnerung mit dem Namen "Buy milk" abrufen

```sh
x mac re get "Buy milk"
```

Die Erinnerung mit dem Titel "Buy milk" entfernen

```sh
x mac re rm "Buy milk"
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | Alle Erinnerungen auflisten |
| [x mac re add](#x-mac-re-add) | Eine neue Erinnerung hinzufügen |
| [x mac re comp](#x-mac-re-comp) | Eine bestimmte Erinnerung als erledigt markieren |
| [x mac re rm](#x-mac-re-rm) | Eine bestimmte Erinnerung entfernen |
| [x mac re update](#x-mac-re-update) | Titel oder Uhrzeit einer Erinnerung aktualisieren |
| [x mac re get](#x-mac-re-get) | Detaillierte Informationen zu einer bestimmten Erinnerung abrufen |


### x mac re ls

Alle Erinnerungen auflisten


- **Verwendung**:

```sh
x mac re ls
```

### x mac re add

Eine neue Erinnerung hinzufügen


- **Beispiele**:

Eine Erinnerung mit dem Titel "Buy milk" am 25. Juni 2025 um 18:00 Uhr hinzufügen

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **Verwendung**:

```sh
x mac re add <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Erinnerungstitel |
| `#2` | Datum (z. B. 2025-06-24) |
| `#3` | Uhrzeit (z. B. 09:30) |


### x mac re comp

Eine bestimmte Erinnerung als erledigt markieren


- **Beispiele**:

Die Erinnerung mit dem Titel "Buy milk" als erledigt markieren

```sh
x mac re comp "Buy milk"
```

- **Verwendung**:

```sh
x mac re comp|complete <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Erinnerungstitel |


### x mac re rm

Eine bestimmte Erinnerung entfernen


- **Beispiele**:

Die Erinnerung mit dem Titel "Buy milk" entfernen

```sh
x mac re rm "Buy milk"
```

- **Verwendung**:

```sh
x mac re rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Erinnerungstitel |


### x mac re update

Titel oder Uhrzeit einer Erinnerung aktualisieren


- **Beispiele**:

Die Erinnerung "Buy milk" in "Buy milk,egg" ändern und die Uhrzeit auf den 25. Juni 2025, 19:00 Uhr setzen

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **Verwendung**:

```sh
x mac re update <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ursprünglicher Erinnerungstitel |
| `#2` | Neuer Erinnerungstitel |
| `#3` | Datum und Uhrzeit (z. B. 2025-06-24 20:30) |


### x mac re get

Detaillierte Informationen zu einer bestimmten Erinnerung abrufen


- **Beispiele**:

Die detaillierten Informationen für die Erinnerung mit dem Namen "Buy milk" abrufen

```sh
x mac re get "Buy milk"
```

- **Verwendung**:

```sh
x mac re get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Erinnerungstitel |
