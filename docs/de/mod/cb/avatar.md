---
url: /de/mod/cb/avatar.md
---
# x cb avatar

Benutzer-Adressbuchverwaltung

## Beispiele

Den Benutzer &lt;user_path&gt; zum Adressbuch der aktuellen Sitzung hinzufügen

```sh
x cb avatar add <key> <user_path>
```

&lt;key&gt; verwenden, um den im Adressbuch unter &lt;user_path&gt; gespeicherten Benutzer als Repository-Mitarbeiter hinzuzufügen

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | Alle Adressbücher des aktuellen Sitzungsverlaufs auflisten |
| [x cb avatar add](#x-cb-avatar-add) | Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten |
| [x cb avatar get](#x-cb-avatar-get) | Den Wert des Adressbucheintrags über den Schlüssel abrufen |


### x cb avatar ls

Alle Adressbücher des aktuellen Sitzungsverlaufs auflisten


- **Verwendung**:

```sh
x cb avatar ls
```

### x cb avatar add

Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten


- **Verwendung**:

```sh
x cb avatar add|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
| `#2` | Adressbuchwert |


### x cb avatar get

Den Wert des Adressbucheintrags über den Schlüssel abrufen


- **Verwendung**:

```sh
x cb avatar get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
