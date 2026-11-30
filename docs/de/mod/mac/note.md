---
url: /de/mod/mac/note.md
---
# x mac note

Kommandozeilen-Schnittstelle für Apple Notes


::: tip
Wenn beim ersten Start Berechtigungsprobleme auftreten, öffnen Sie [Systemeinstellungen] &gt; [Datenschutz & Sicherheit] &gt; [Automatisierung] und erlauben Sie Ihrer Terminal-App (z. B. Terminal, iTerm, x, Alfred) den Zugriff auf die Notizen-App.
:::


## Beispiele

Eine Notiz mit dem Namen note1 hinzufügen

```sh
x mac note add note1
```

Die Notiz mit dem Namen note1 öffnen

```sh
x mac note open note1
```

Die Notiz mit dem Namen note1 löschen

```sh
x mac note rm note1
```

Alle Apple Notes-Notizen auflisten

```sh
x mac note ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | Alle Apple-Notes-Memos auflisten |
| [x mac note get](#x-mac-note-get) | Detaillierte Informationen zu einer bestimmten Notiz abrufen |
| [x mac note open](#x-mac-note-open) | Eine Notiz nach ihrem Namen öffnen |
| [x mac note open_new](#x-mac-note-open-new) | Eine neue leere Notiz öffnen |
| [x mac note add](#x-mac-note-add) | Eine neue Notiz hinzufügen |
| [x mac note add_folder](#x-mac-note-add-folder) | Einen neuen Ordner hinzufügen |
| [x mac note rm](#x-mac-note-rm) | Eine Notiz nach ihrem Namen löschen |
| [x mac note rm_folder](#x-mac-note-rm-folder) | Einen Ordner nach seinem Namen löschen |


### x mac note ls

Alle Apple-Notes-Memos auflisten


- **Verwendung**:

```sh
x mac note ls
```

### x mac note get

Detaillierte Informationen zu einer bestimmten Notiz abrufen


- **Beispiele**:

Detaillierte Informationen über die Notiz mit dem Titel "note1" abrufen

```sh
x mac re get "note1"
```

- **Verwendung**:

```sh
x mac note get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Notiztitel |


### x mac note open

Eine Notiz nach ihrem Namen öffnen


- **Beispiele**:

Das Memo mit dem Namen note1 öffnen

```sh
x mac note open note1
```

- **Verwendung**:

```sh
x mac note open|open_note <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Notizname |


### x mac note open_new

Eine neue leere Notiz öffnen


- **Verwendung**:

```sh
x mac note open_new
```

### x mac note add

Eine neue Notiz hinzufügen


- **Beispiele**:

Ein Memo mit dem Namen note1 hinzufügen

```sh
x mac note add note1
```

Ein Memo namens note1 zum Ordner x-cmd hinzufügen

```sh
x mac note add x-cmd note1
```

Ein Memo namens note1 zum Unterordner mac im Ordner x-cmd hinzufügen

```sh
x mac note add x-cmd mac note1
```

- **Verwendung**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des übergeordneten Ordners |
| `#2` | Name des untergeordneten Ordners |
| `#3` | Notizname |


### x mac note add_folder

Einen neuen Ordner hinzufügen


- **Beispiele**:

Einen Ordner namens x-cmd hinzufügen

```sh
x mac note add_folder x-cmd
```

Einen Unterordner namens mac zum Ordner x-cmd hinzufügen

```sh
x mac note add_folder x-cmd mac
```

- **Verwendung**:

```sh
x mac note add_folder <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ordnername |
| `#2` | Name des untergeordneten Ordners |


### x mac note rm

Eine Notiz nach ihrem Namen löschen


- **Beispiele**:

Das Memo mit dem Namen note1 löschen

```sh
x mac note rm note1
```

Das Memo namens "note1" aus dem Ordner x-cmd löschen

```sh
x mac note rm x-cmd note1
```

Das Memo note1 im Unterordner mac des Ordners x-cmd löschen

```sh
x mac note rm x-cmd mac note1
```

- **Verwendung**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des übergeordneten Ordners |
| `#2` | Name des untergeordneten Ordners |
| `#3` | Notizname |


### x mac note rm_folder

Einen Ordner nach seinem Namen löschen


- **Beispiele**:

Den Ordner x-cmd löschen

```sh
x mac note rm_folder x-cmd
```

Das Unterverzeichnis mac im Ordner x-cmd löschen

```sh
x mac note rm_folder x-cmd mac
```

- **Verwendung**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ordnername |
| `#2` | Name des untergeordneten Ordners |
