---
url: /mod/id.md
---
# x id

Enhanced `id` command with colorized, structured output.

Displays UID, GID, and group memberships in a readable format.

Output is structured for easy display and simple grep filtering.



Auto-detects TTY and disables colors when output is piped.

Falls back to native `id` command for unknown options.


::: tip Output fields:
- uid: User ID and name
- gid: Primary group ID and name
- groups: All supplementary groups
:::


## Examples

Show current user UID, GID and groups (colorized)

```sh
x id
```

Show identity for specific user

```sh
x id root
```

Execute native id command with arguments

```sh
x id --exec -u
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x id cat](/mod/id/cat.md) | Display formatted user identity (default) |
| [x id uid](/mod/id/uid.md) | Show numeric UID only |
| [x id uid_](/mod/id/uid_.md) | Show UID result in x_ variable |
| [x id gid](/mod/id/gid.md) | Show numeric GID only |
| [x id gid_](/mod/id/gid_.md) | Show GID result in x_ variable |
