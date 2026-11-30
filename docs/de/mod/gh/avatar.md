---
url: /de/mod/gh/avatar.md
---
# x gh avatar

Benutzer-Adressbuchverwaltung

## Beispiele

Den Benutzer &lt;user_path&gt; zum Adressbuch der aktuellen Sitzung hinzufügen
Den unter &lt;key&gt; im Adressbuch gespeicherten Benutzer &lt;user_path&gt; als Repository-Mitarbeiter hinzufügen


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | Alle Adressbücher der aktuellen Sitzung auflisten |
| [x gh avatar add](#x-gh-avatar-add) | Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten |
| [x gh avatar get](#x-gh-avatar-get) | Den Wert des Adresbuchdatensatzes über den Schlüssel abrufen |


### x gh avatar ls

Alle Adressbücher der aktuellen Sitzung auflisten


- **Verwendung**:

```sh
x gh avatar ls
```

### x gh avatar add

Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten


- **Verwendung**:

```sh
x gh avatar add|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
| `#2` | Adressbuchwert |


### x gh avatar get

Den Wert des Adresbuchdatensatzes über den Schlüssel abrufen


- **Verwendung**:

```sh
x gh avatar get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
