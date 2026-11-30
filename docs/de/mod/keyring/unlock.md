---
url: /de/mod/keyring/unlock.md
---
# x keyring unlock

Optional, unter macOS echte Entsperrung; andere OS no-op + Hinweis (daemon-verwaltet)


::: tip
Nur macOS: Die Schlüsselbunde anderer OS werden von Daemon / Anmeldesitzung entsperrt; es gibt kein CLI-Unlock. Linux secret_service / kwallet werden bei der Benutzeranmeldung automatisch entsperrt, die Windows Credential Manager beim Benutzerlogin. Um eine erneute Entsperrung zu erzwingen, abmelden und wieder anmelden.
:::


## Beispiele

Unter macOS wird nach dem Passwort gefragt; andere OS no-op + Hinweis

```sh
x keyring unlock
```

macOS-Skript: Passwort einmal durchleiten, um zu entsperren

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Verwendung

```sh
x keyring unlock
```