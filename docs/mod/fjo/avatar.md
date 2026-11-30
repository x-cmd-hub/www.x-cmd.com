---
url: /mod/fjo/avatar.md
---
# x fjo avatar

user addressbook management

## Examples

Add the user &lt;user_path&gt; to the addressbook of the current session

```sh
x fjo avatar add <key> <user_path>
```

Using &lt;key&gt; recorded in the address book &lt;user_path&gt; to add the user as a repository collaborator

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | List all address books for the current session record |
| [x fjo avatar add](#x-fjo-avatar-add) | Add or Edit the key and value in the address book |
| [x fjo avatar get](#x-fjo-avatar-get) | Get the value of the address book record by key |


### x fjo avatar ls

List all address books for the current session record


- **Usage**:

```sh
x fjo avatar ls
```

### x fjo avatar add

Add or Edit the key and value in the address book


- **Usage**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
| `#2` | address book value |


### x fjo avatar get

Get the value of the address book record by key


- **Usage**:

```sh
x fjo avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
