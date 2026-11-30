---
url: /mod/hub/access.md
---
# x hub access

Access control — set files as public or grant access to specific users

## Examples

Make a cloud file publicly accessible

```sh
x hub access set --public <path>
```

Grant a user access to the cloud file

```sh
x hub access set --user <username> <path>
```

Grant multiple users access to the cloud file (comma-separated)

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

Remove all non-owner access to the file

```sh
x hub access unset <path>
```

Revoke a specific user's access

```sh
x hub access unset --user <username> <path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | Set file access permissions (public or specific users) |
| [x hub access unset](#x-hub-access-unset) | Revoke access; without --user removes all non-owners, with --user removes specific users |


### x hub access set

Set file access permissions (public or specific users)


- **Usage**:

```sh
x hub access set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Cloud file path |


### x hub access unset

Revoke access; without --user removes all non-owners, with --user removes specific users


- **Usage**:

```sh
x hub access unset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` |  |
