---
url: /mod/keyring/get.md
---
# x keyring get

Retrieve an already-stored password from the keychain

## Examples

namespace defaults to x-cmd-&lt;UID&gt;; use --ns to read another namespace's entry

```sh
x keyring get --ns alice github
```

## Usage

```sh
x keyring get [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-&lt;UID&gt;) |
