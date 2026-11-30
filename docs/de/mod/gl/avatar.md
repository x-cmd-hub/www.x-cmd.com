---
url: /de/mod/gl/avatar.md
---
# x gl avatar

Benutzeradressbuchverwaltung

## Beispiele

Den Benutzer &lt;user_id&gt; zum Adressbuch der aktuellen Sitzung hinzufügen
Den im Adressbuch unter &lt;key&gt; gespeicherten Benutzer &lt;user_id&gt; als Repository-Mitglied hinzufügen


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | Alle Adressbücher der aktuellen Sitzungsaufzeichnung auflisten |
| [x gl avatar add](#x-gl-avatar-add) | Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten |
| [x gl avatar get](#x-gl-avatar-get) | Den Wert des Adressbucheintrags über den Schlüssel abrufen |


### x gl avatar ls

Alle Adressbücher der aktuellen Sitzungsaufzeichnung auflisten


- **Verwendung**:

```sh
x gl avatar ls
```

### x gl avatar add

Schlüssel und Wert im Adressbuch hinzufügen oder bearbeiten


- **Verwendung**:

```sh
x gl avatar add|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
| `#2` | Adressbuchwert |


### x gl avatar get

Den Wert des Adressbucheintrags über den Schlüssel abrufen


- **Verwendung**:

```sh
x gl avatar get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
