---
url: /de/mod/tea/avatar.md
---
# x tea avatar

Verwaltung des Benutzeradressbuchs

## Beispiele

Den Benutzer &lt;user_path&gt; zum Adressbuch der aktuellen Sitzung hinzufügen

```sh
x tea avatar add <key> <user_path>
```

&lt;key&gt; im Adressbuch &lt;user_path&gt; verwenden, um den Benutzer als Repository-Mitarbeiter hinzuzufügen

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | Alle Adressbücher des aktuellen Sitzungsverlaufs auflisten |
| [x tea avatar add](#x-tea-avatar-add) | Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten |
| [x tea avatar get](#x-tea-avatar-get) | Den Wert des Adressbucheintrags über den Schlüssel abrufen |


### x tea avatar ls

Alle Adressbücher des aktuellen Sitzungsverlaufs auflisten


- **Verwendung**:

```sh
x tea avatar ls
```

### x tea avatar add

Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten


- **Verwendung**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
| `#2` | Adressbuchwert |


### x tea avatar get

Den Wert des Adressbucheintrags über den Schlüssel abrufen


- **Verwendung**:

```sh
x tea avatar get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
