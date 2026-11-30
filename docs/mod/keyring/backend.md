---
url: /mod/keyring/backend.md
---
# x keyring backend

Switch or query the OS backend (keychain / secret_service / kwallet / windows / null)


::: tip
Priority: env &gt; marker file &gt; OS autodetect (Darwin = keychain, Linux = secret_service, Windows = local Credential Manager).
:::

::: tip
`windows` backend: stores in Windows Credential Manager (`x keyring backend set windows`); first call has ~1s cold start, fine for low-frequency access.
:::

::: tip
`null` = disable keyring; useful for CI / sandbox.
:::


## Examples

List available backends

```sh
x keyring backend ls
```

Show the active backend

```sh
x keyring backend get
```

Pin to secret_service

```sh
x keyring backend set secret_service
```

Pin to Windows Credential Manager

```sh
x keyring backend set windows
```

Disable the keychain entirely (refuses all ops)

```sh
x keyring backend set null
```

## Usage

```sh
x keyring backend
```