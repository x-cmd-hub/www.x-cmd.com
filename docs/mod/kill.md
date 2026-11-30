---
url: /mod/kill.md
---
# x kill

Enhanced kill command with recursive process killing, port-based killing, signal listing and more features

## Examples

View all available signals in the current system using an TUI

```sh
x kill -l
```

List all signals in JSON format

```sh
x kill -l --json
```

Kill all processes listening on ports 80 and 443

```sh
x kill byport
```

Caution: Recursively kill process 1234 and all its children

```sh
x kill tree 1234
```

Caution: Recursively kill process 1234 with KILL signal

```sh
x kill tree -s KILL 1234
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x kill --ls](/mod/kill/--ls.md) | List available signal |
| [x kill byport](/mod/kill/byport.md) | Kill processes by port (currently supports 80/443 ports only) |
| [x kill byfp](/mod/kill/byfp.md) | Kill processes after fingerprint verification |
| [x kill tree](/mod/kill/tree.md) | Recursively kill process and all its child processes |
