---
url: /mod/mac/note.md
---
# x mac note

Command Line Interface for Apple Notes


::: tip
If you encounter permission issues when running for the first time, go to [System Settings] &gt; [Privacy & Security] &gt; [Automation] and grant your terminal app (e.g., Terminal, iTerm, x, Alfred) permission to access the Notes app.
:::


## Examples

Add a memo with the name note1

```sh
x mac note add note1
```

Open the memo named note1

```sh
x mac note open note1
```

Delete the memo named note1

```sh
x mac note rm note1
```

List all Apple Notes memos

```sh
x mac note ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | List all Apple Notes memos |
| [x mac note get](#x-mac-note-get) | Get detailed information of a specific note |
| [x mac note open](#x-mac-note-open) | Open a note by its name |
| [x mac note open_new](#x-mac-note-open-new) | Open a new blank note |
| [x mac note add](#x-mac-note-add) | Add a new note |
| [x mac note add_folder](#x-mac-note-add-folder) | Add a new folder |
| [x mac note rm](#x-mac-note-rm) | Delete a note by its name |
| [x mac note rm_folder](#x-mac-note-rm-folder) | Delete a folder by its name |


### x mac note ls

List all Apple Notes memos


- **Usage**:

```sh
x mac note ls
```

### x mac note get

Get detailed information of a specific note


- **Examples**:

Get detailed information about the note titled "note1"

```sh
x mac re get "note1"
```

- **Usage**:

```sh
x mac note get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | note title |


### x mac note open

Open a note by its name


- **Examples**:

Open the memo named note1

```sh
x mac note open note1
```

- **Usage**:

```sh
x mac note open|open_note <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Note name |


### x mac note open_new

Open a new blank note


- **Usage**:

```sh
x mac note open_new
```

### x mac note add

Add a new note


- **Examples**:

Add a memo with the name note1

```sh
x mac note add note1
```

Add a memorandum named note1 to the x-cmd folder

```sh
x mac note add x-cmd note1
```

Add a memo named note1 to the mac subfolder within the x-cmd folder

```sh
x mac note add x-cmd mac note1
```

- **Usage**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Parent folder name |
| `#2` | Child folder name |
| `#3` | Note name |


### x mac note add_folder

Add a new folder


- **Examples**:

Add a folder named x-cmd

```sh
x mac note add_folder x-cmd
```

Add a subfolder named mac to the x-cmd folder

```sh
x mac note add_folder x-cmd mac
```

- **Usage**:

```sh
x mac note add_folder <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Folder name |
| `#2` | Child folder name |


### x mac note rm

Delete a note by its name


- **Examples**:

Delete the memo named note1

```sh
x mac note rm note1
```

Delete the memo named "note1" from the x-cmd folder

```sh
x mac note rm x-cmd note1
```

Delete the note1 memo located within the mac subfolder of the x-cmd folder

```sh
x mac note rm x-cmd mac note1
```

- **Usage**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Parent folder name |
| `#2` | Child folder name |
| `#3` | Note name |


### x mac note rm_folder

Delete a folder by its name


- **Examples**:

Delete the x-cmd folder

```sh
x mac note rm_folder x-cmd
```

Delete the macOS subdirectory within the x-cmd folder

```sh
x mac note rm_folder x-cmd mac
```

- **Usage**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Folder name |
| `#2` | Child folder name |
