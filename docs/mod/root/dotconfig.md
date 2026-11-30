---
url: /mod/root/dotconfig.md
---
# x root dotconfig

Map x-cmd module configuration to ~/.config for easy global synchronization with tools like chezmoi

## Examples

Activate dotconfig link, move config to ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

Check current status of dotconfig link

```sh
x root dotconfig status
```

Check if dotconfig is activated

```sh
x root dotconfig isactivated
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | Activate dotconfig link, move config directory to ~/.config/x-cmd-cfg and create symlink |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | Check if dotconfig link is activated |
| [x root dotconfig status](#x-root-dotconfig-status) | Show current status of dotconfig link |


### x root dotconfig activate

Activate dotconfig link, move config directory to ~/.config/x-cmd-cfg and create symlink


- **Usage**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

Check if dotconfig link is activated


- **Usage**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

Show current status of dotconfig link


- **Usage**:

```sh
x root dotconfig status
```