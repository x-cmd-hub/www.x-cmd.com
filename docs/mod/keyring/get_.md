---
url: /mod/keyring/get_.md
---
# x keyring get_

script-friendly get — writes to a variable; for byte-exact round-trip inside scripts


::: tip
Difference from `get`: writes to a shell variable instead of stdout — no trailing-newline side-effect from `$()`, useful when the value must round-trip byte-exact or be reprocessed.
:::


## Examples

Capture password into $x_ in the current shell for further processing

```sh
x keyring get_ github
```

## Usage

```sh
x keyring get_ [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-&lt;UID&gt;) |
