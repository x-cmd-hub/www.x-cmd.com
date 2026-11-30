---
url: /mod/keyring/lock.md
---
# x keyring lock

Optional, macOS real lock; other OS no-op + note

## Examples

macOS real; Linux / Windows are daemon-managed, no-op + note

```sh
x keyring lock
```

Windows screen lock (macOS / Linux use OS-native Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## Usage

```sh
x keyring lock
```