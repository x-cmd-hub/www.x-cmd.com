---
url: /de/mod/hub/access.md
---
# x hub access

Zugriffskontrolle — Dateien öffentlich machen oder bestimmten Benutzern Zugriff gewähren

## Beispiele

Eine Cloud-Datei öffentlich zugänglich machen

```sh
x hub access set --public <path>
```

Einem Benutzer Zugriff auf die Cloud-Datei geben

```sh
x hub access set --user <username> <path>
```

Mehreren Benutzern Zugriff auf die Cloud-Datei geben (kommagetrennt)

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

Allen Zugriff Nicht-Eigentümer auf die Datei entfernen

```sh
x hub access unset <path>
```

Zugriff eines bestimmten Benutzers widerrufen

```sh
x hub access unset --user <username> <path>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | Dateizugriffsrechte festlegen (öffentlich oder bestimmte Benutzer) |
| [x hub access unset](#x-hub-access-unset) | Zugriff widerrufen; ohne --user werden alle Nicht-Eigentümer entfernt, mit --user bestimmte Benutzer |


### x hub access set

Dateizugriffsrechte festlegen (öffentlich oder bestimmte Benutzer)


- **Verwendung**:

```sh
x hub access set <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Cloud-Datei |


### x hub access unset

Zugriff widerrufen; ohne --user werden alle Nicht-Eigentümer entfernt, mit --user bestimmte Benutzer


- **Verwendung**:

```sh
x hub access unset <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` |  |
