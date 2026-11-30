---
url: /mod/keyring/set.md
---
# x keyring set

Write a password to the keychain; namespace defaults to x-cmd-&lt;UID&gt;. Pipe the password via stdin (or tty silent prompt)


::: tip
Positional order: service first, optional password second. The namespace is no longer positional — it goes through `--ns`.
:::


## Examples

Silent tty prompt for the password

```sh
x keyring set github alice
```

Pipe via stdin in a script (prefer printf, not echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

Override the default namespace so deploy-bot has its own slot

```sh
x keyring set --ns deploy-bot github alice
```

## Usage

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | service name |
| `#2` | password (omit to read from stdin / tty prompt) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--ns`, `--namespace` | namespace name (default x-cmd-&lt;UID&gt;) |
