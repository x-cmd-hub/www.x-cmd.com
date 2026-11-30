---
url: /mod/ssh.md
---
# x ssh

Provides enhanced SSH connections with x-cmd tool deployment to remote hosts.

## Examples

Example: deploy x-cmd tool to remote host

```sh
x ssh setup user@hostname
```

## Usage

```sh
x ssh [SUB_COMMAND] <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Host |
| `#n` | extends `ssh` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ssh setup](/mod/ssh/setup.md) | Deploy x-cmd tool to remote host |
