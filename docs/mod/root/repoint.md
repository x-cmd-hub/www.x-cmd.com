---
url: /mod/root/repoint.md
---
# x root repoint

Manage where the x-cmd root directory (`___X_CMD_ROOT`) actually points — relocate the root instance folder elsewhere, leaving a symlink at the original location

## Examples

Show the actual path the x-cmd root directory points to

```sh
x root repoint
```

Relocate the root instance folder to ~/disk2/x-cmd-root; the original ___X_CMD_ROOT path remains as a symlink pointing to it

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Undo the repoint, moving the root instance folder back to the default path

```sh
x root repoint revoke
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x root repoint current](#x-root-repoint-current) | Show the actual path the x-cmd root directory points to (the real path after resolving symlinks) |
| [x root repoint apply](#x-root-repoint-apply) | Move the x-cmd root instance folder to the target path and make `___X_CMD_ROOT` point to it via a symlink (the target path must not exist) |
| [x root repoint revoke](#x-root-repoint-revoke) | Undo repoint — move the root instance folder back to the default `___X_CMD_ROOT` path and remove the symlink |


### x root repoint current

Show the actual path the x-cmd root directory points to (the real path after resolving symlinks)


- **Usage**:

```sh
x root repoint current
```

### x root repoint apply

Move the x-cmd root instance folder to the target path and make `___X_CMD_ROOT` point to it via a symlink (the target path must not exist)


- **Examples**:

Move the root instance folder to ~/disk2/x-cmd-root; `___X_CMD_ROOT` becomes a symlink to it

```sh
x root repoint apply ~/disk2/x-cmd-root
```

- **Usage**:

```sh
x root repoint apply <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target folder path (must not exist; created automatically during the move) |


### x root repoint revoke

Undo repoint — move the root instance folder back to the default `___X_CMD_ROOT` path and remove the symlink


- **Examples**:

Move back to the default path, restoring `___X_CMD_ROOT` as a real folder

```sh
x root repoint revoke
```

- **Usage**:

```sh
x root repoint revoke
```