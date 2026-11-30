---
url: /mod/gt/avatar.md
---
# x gt avatar

user addressbook management

## Examples

Add the user &lt;user_path&gt; to the addressbook of the current session
Using &lt;key&gt; recorded in the address book &lt;user_path&gt; to add the user as a repository collaborator


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | List all address books for the current session record |
| [x gt avatar add](#x-gt-avatar-add) | Add or Edit the key and value in the address book |
| [x gt avatar get](#x-gt-avatar-get) | Get the value of the address book record by key |


### x gt avatar ls

List all address books for the current session record


- **Usage**:

```sh
x gt avatar ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--raw` | output format as key=value |


### x gt avatar add

Add or Edit the key and value in the address book


- **Usage**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
| `#2` | address book value |


### x gt avatar get

Get the value of the address book record by key


- **Usage**:

```sh
x gt avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
