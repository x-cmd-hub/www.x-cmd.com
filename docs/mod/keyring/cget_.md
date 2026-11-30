---
url: /mod/keyring/cget_.md
---
# x keyring cget_

script-friendly cget — iCloud Keychain get into a variable; for byte-exact round-trip inside scripts


::: tip
Difference from `cget`: writes to a shell variable instead of stdout — no trailing-newline side-effect from `$()`.
:::


## Usage

```sh
x keyring cget_ [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-keyring, shared across Apple devices) |
