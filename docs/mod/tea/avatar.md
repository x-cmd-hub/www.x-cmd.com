---
url: /mod/tea/avatar.md
---
# x tea avatar

user addressbook management

## Examples

Add the user &lt;user_path&gt; to the addressbook of the current session

```sh
x tea avatar add <key> <user_path>
```

Using &lt;key&gt; recorded in the address book &lt;user_path&gt; to add the user as a repository collaborator

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | List all address books for the current session record |
| [x tea avatar add](#x-tea-avatar-add) | Add or Edit the key and value in the address book |
| [x tea avatar get](#x-tea-avatar-get) | Get the value of the address book record by key |


### x tea avatar ls

List all address books for the current session record


- **Usage**:

```sh
x tea avatar ls
```

### x tea avatar add

Add or Edit the key and value in the address book


- **Usage**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
| `#2` | address book value |


### x tea avatar get

Get the value of the address book record by key


- **Usage**:

```sh
x tea avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
