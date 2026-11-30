---
url: /mod/keyring/cset.md
---
# x keyring cset

iCloud Keychain set (macOS-only) — syncs to Apple devices


::: tip
Requires iCloud Keychain enabled in System Settings. On Linux / Windows, `x keyring cset` exits 64 immediately.
:::


## Usage

```sh
x keyring cset [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service name |
| `#2` | password (omit to read from stdin / tty prompt) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-keyring, shared across Apple devices) |
