---
url: /mod/keyring/cls.md
---
# x keyring cls

iCloud Keychain list (macOS-only)


::: tip
Parses `security dump-keychain` output (default search list includes iCloud), filters same as `ls`. Current namespace by default; `-a` lists all.
:::


## Usage

```sh
x keyring cls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | optional service filter |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-keyring, shared across Apple devices) |
| `-a`, `--all` | list every namespace |
