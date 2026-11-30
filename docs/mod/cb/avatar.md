---
url: /mod/cb/avatar.md
---
# x cb avatar

user addressbook management

## Examples

Add the user &lt;user_path&gt; to the addressbook of the current session

```sh
x cb avatar add <key> <user_path>
```

Using &lt;key&gt; recorded in the address book &lt;user_path&gt; to add the user as a repository collaborator

```sh
x cb repo collaborator add --repo <owner_repo> <key>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb avatar ls](#x-cb-avatar-ls) | List all address books for the current session record |
| [x cb avatar add](#x-cb-avatar-add) | Add or Edit the key and value in the address book |
| [x cb avatar get](#x-cb-avatar-get) | Get the value of the address book record by key |


### x cb avatar ls

List all address books for the current session record


- **Usage**:

```sh
x cb avatar ls
```

### x cb avatar add

Add or Edit the key and value in the address book


- **Usage**:

```sh
x cb avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
| `#2` | address book value |


### x cb avatar get

Get the value of the address book record by key


- **Usage**:

```sh
x cb avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
