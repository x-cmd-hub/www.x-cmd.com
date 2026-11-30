---
url: /de/mod/keyring/lock.md
---
# x keyring lock

Optional, unter macOS echte Sperre; andere OS no-op + Hinweis

## Beispiele

Unter macOS echte Sperre; Linux / Windows werden vom Daemon verwaltet, no-op + Hinweis

```sh
x keyring lock
```

Windows-Bildschirmsperre (macOS / Linux nutzen die eigene des Systems: Cmd-Ctrl-Q / Super-L)

```sh
x keyring lock --screen
```

## Verwendung

```sh
x keyring lock
```