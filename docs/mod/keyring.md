---
url: /mod/keyring.md
---
# x keyring

System-level encrypted local note: persist keys / credentials / critical info (API tokens / SSH private keys / DB passwords / TLS certs / service accounts / any sensitive data you don't want plaintext) into the OS-native encrypted credential store (macOS Keychain / Linux SecretService / KWallet / Windows Credential Manager), protected by OS-level security, at-rest encryption on the local machine. Accessible across shells and sessions without .env files or shell history. Namespace defaults to x-cmd-&lt;UID&gt;. For per-access auth / network approval / cross-device sync, use op/bw/vault.


::: tip
Use scope: local + OS-level encryption + at-rest = small encrypted note. Fits: anything you don't want plaintext — API tokens / SSH private keys / DB passwords / recovery codes / TLS client certs / service accounts. Doesn't fit: per-access auth / network approval (`op/bw/vault`) / cross-device sync (iCloud Keychain via `cget/cset/cls`, or a different tool).
:::

::: tip
UID namespace: `--ns` defaults to x-cmd-&lt;UID&gt;. Same-UID scripts overwrite each other (last write wins). For independent slots, give each `--ns` (e.g. `--ns deploy-bot`, `--ns ci-runner`).
:::

::: tip
`set` input: pipe `printf '%s' "$pw" | x keyring set ...` (avoid `echo`, trailing newline); or tty silent prompt. Empty password rejected.
:::

::: tip
Same-UID scripts can dump all your entries: macOS `security find-generic-password -w`, Linux `secret-tool search` + DBus, Windows `CredEnumerate`. x keyring does not block this — OS model is the same on all three. Keep critical entries out of OS keychain; use op/bw/vault for truly sensitive.
:::

::: tip
`lock` / `unlock` is macOS-only; other OS is daemon-managed, no CLI. **Core flow is at-rest encryption; lock/unlock is optional.**
:::


## Examples

Persist: write the token / private key / critical info to keychain entry (github, alice)

```sh
x keyring set github alice
```

Retrieve: $(x keyring get github alice) inside a script reads the secret directly

```sh
x keyring get github alice
```

Scripted: pipe password via stdin to avoid leaving plaintext in shell history

```sh
printf '%s' "$pw" | x keyring set github alice
```

Audit: list what entries I have stored

```sh
x keyring ls
```

Optional: macOS real keychain lock; Linux / Windows are daemon-managed, no-op + note

```sh
x keyring lock
```

iCloud Keychain (macOS): same as `set` but synced to Apple devices

```sh
x keyring cset github alice
```

Backend switch: Linux SecretService / KWallet, macOS Keychain

```sh
x keyring backend set secret_service
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x keyring get](/mod/keyring/get.md) | Retrieve an already-stored password from the keychain |
| [x keyring get_](/mod/keyring/get_.md) | script-friendly get — writes to a variable; for byte-exact round-trip inside scripts |
| [x keyring set](/mod/keyring/set.md) | Write a password to the keychain; namespace defaults to x-cmd-&lt;UID&gt;. Pipe the password via stdin (or tty silent prompt) |
| [x keyring ls](/mod/keyring/ls.md) | List entries (current UID by default); output is service&lt;TAB&gt;namespace |
| [x keyring rm](/mod/keyring/rm.md) | Delete an entry |
| [x keyring lock](/mod/keyring/lock.md) | Optional, macOS real lock; other OS no-op + note |
| [x keyring unlock](/mod/keyring/unlock.md) | Optional, macOS real unlock; other OS no-op + note (daemon-managed) |
| [x keyring cget](/mod/keyring/cget.md) | iCloud Keychain get (macOS-only; `c` = cloud) — bypasses login keychain, syncs across Apple devices |
| [x keyring cget_](/mod/keyring/cget_.md) | script-friendly cget — iCloud Keychain get into a variable; for byte-exact round-trip inside scripts |
| [x keyring cset](/mod/keyring/cset.md) | iCloud Keychain set (macOS-only) — syncs to Apple devices |
| [x keyring cls](/mod/keyring/cls.md) | iCloud Keychain list (macOS-only) |
| [x keyring crm](/mod/keyring/crm.md) | iCloud Keychain delete (macOS-only) |
| [x keyring backend](/mod/keyring/backend.md) | Switch or query the OS backend (keychain / secret_service / kwallet / windows / null) |
