---
url: /mod/keyring/ls.md
---
# x keyring ls

List entries (current UID by default); output is service&lt;TAB&gt;namespace


::: tip
Backend determines enumeration: keychain parses `security dump-keychain` (real genp list); KWallet uses `kwalletcli5 -l`; SecretService has no global list — only `secret-tool search service <svc>`. On Linux, `-a` (list all namespaces) often returns empty; that's by design.
:::


## Examples

List current UID's entries

```sh
x keyring ls
```

Filter by service

```sh
x keyring ls github
```

Show entries under a specific namespace

```sh
x keyring ls --ns alice
```

List every namespace (escape UID isolation)

```sh
x keyring ls -a
```

## Usage

```sh
x keyring ls [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | optional service filter |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-&lt;UID&gt;) |
| `-a`, `--all` | List every namespace (escape UID isolation) |
