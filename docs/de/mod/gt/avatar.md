---
url: /de/mod/gt/avatar.md
---
# x gt avatar

Adressbuchverwaltung des Benutzers

## Beispiele

Den Benutzer &lt;user_path&gt; zur Adressliste der aktuellen Sitzung hinzufügen
Den in der Adressliste &lt;user_path&gt; gespeicherten &lt;key&gt; verwenden, um den Benutzer als Repository-Mitarbeiter hinzuzufügen


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | Alle Adressbücher der aktuellen Sitzung auflisten |
| [x gt avatar add](#x-gt-avatar-add) | &lt;key&gt; und &lt;value&gt; im Adressbuch hinzufügen oder bearbeiten |
| [x gt avatar get](#x-gt-avatar-get) | Den Wert des Adressbucheintrags über den Schlüssel abrufen |


### x gt avatar ls

Alle Adressbücher der aktuellen Sitzung auflisten


- **Verwendung**:

```sh
x gt avatar ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--raw` | Ausgabeformat als Schlüssel=Wert |


### x gt avatar add

&lt;key&gt; und &lt;value&gt; im Adressbuch hinzufügen oder bearbeiten


- **Verwendung**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
| `#2` | Adressbuchwert |


### x gt avatar get

Den Wert des Adressbucheintrags über den Schlüssel abrufen


- **Verwendung**:

```sh
x gt avatar get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Adressbuchschlüssel |
