---
url: /mod/keyring/unlock.md
---
# x keyring unlock

Optional, macOS real unlock; other OS no-op + note (daemon-managed)


::: tip
macOS-only: other OS keychains are unlocked by daemon / login session; no CLI unlock. Linux secret_service / kwallet auto-unlock on user login; Windows CM auto-unlocks on user logon. To force re-unlock, logoff and back in.
:::


## Examples

macOS prompts for password; other OS no-op + note

```sh
x keyring unlock
```

macOS script: pipe password once to unlock

```sh
x keyring unlock <<<"$KEYCHAIN_PW"
```

## Usage

```sh
x keyring unlock
```