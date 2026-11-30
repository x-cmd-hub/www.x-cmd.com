---
url: /mod/gl/avatar.md
---
# x gl avatar

user addressbook management

## Examples

Add the user &lt;user_id&gt; to the addressbook of the current session
Using &lt;key&gt; recorded in the address book &lt;user_id&gt; to add the user as a repository member


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | List all address books for the current session record |
| [x gl avatar add](#x-gl-avatar-add) | Add or Edit the key and value in the address book |
| [x gl avatar get](#x-gl-avatar-get) | Get the value of the address book record by key |


### x gl avatar ls

List all address books for the current session record


- **Usage**:

```sh
x gl avatar ls
```

### x gl avatar add

Add or Edit the key and value in the address book


- **Usage**:

```sh
x gl avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
| `#2` | address book value |


### x gl avatar get

Get the value of the address book record by key


- **Usage**:

```sh
x gl avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | address book key |
