---
url: /de/mod/fjo/avatar.md
---
# x fjo avatar

Verwaltung des Benutzer-Adressbuchs

## Beispiele

Benutzer &lt;user_path&gt; zum Adressbuch der aktuellen Sitzung hinzufügen

```sh
x fjo avatar add <key> <user_path>
```

&lt;key&gt; verwenden, um den im Adressbuch &lt;user_path&gt; gespeicherten Benutzer als Repository-Mitarbeiter hinzuzufügen

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | Alle Adressbücher des aktuellen Sitzungsverlaufs auflisten |
| [x fjo avatar add](#x-fjo-avatar-add) | Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten |
| [x fjo avatar get](#x-fjo-avatar-get) | Den Wert des Adressbucheintrags über den Schlüssel abrufen |


### x fjo avatar ls

Alle Adressbücher des aktuellen Sitzungsverlaufs auflisten


- **Verwendung**:

```sh
x fjo avatar ls
```

### x fjo avatar add

Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten


- **Verwendung**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
| `#2` | Adressbuchwert |


### x fjo avatar get

Den Wert des Adressbucheintrags über den Schlüssel abrufen


- **Verwendung**:

```sh
x fjo avatar get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
