---
url: /mod/root.md
---
# x root

x-cmd root directory management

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

List all key x-cmd variables and their corresponding directory paths

```sh
x root
```

Activate dotconfig link, move config to ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x root ls](/mod/root/ls.md) | List all key x-cmd variables and their corresponding directory paths |
| [x root repoint](/mod/root/repoint.md) | Manage where the x-cmd root directory (`___X_CMD_ROOT`) actually points — relocate the root instance folder elsewhere, leaving a symlink at the original location |
| [x root dotconfig](/mod/root/dotconfig.md) | Map x-cmd module configuration to ~/.config for easy global synchronization with tools like chezmoi |
