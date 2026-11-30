---
url: /mod/keyring/cget.md
---
# x keyring cget

iCloud Keychain get (macOS-only; `c` = cloud) — bypasses login keychain, syncs across Apple devices

## Usage

```sh
x keyring cget [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-keyring, shared across Apple devices) |
