---
url: /mod/gh/avatar.md
---
# x gh avatar

user addressbook management

## Examples

Add the user &lt;user_path&gt; to the addressbook of the current session
Using &lt;key&gt; recorded in the address book &lt;user_path&gt; to add the user as a repository collaborator


```sh
x gh avatar add <key> <user_path>
x gh repo collaborator add --repo <owner_repo> <key>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh avatar ls](#x-gh-avatar-ls) | List all address books for the current session record |
| [x gh avatar add](#x-gh-avatar-add) | Add or Edit the key and value in the address book |
| [x gh avatar get](#x-gh-avatar-get) | Get the value of the address book record by key |


### x gh avatar ls

List all address books for the current session record


- **Usage**:

```sh
x gh avatar ls
```

### x gh avatar add

Add or Edit the key and value in the address book


- **Usage**:

```sh
x gh avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
| `#2` | address book value |


### x gh avatar get

Get the value of the address book record by key


- **Usage**:

```sh
x gh avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
