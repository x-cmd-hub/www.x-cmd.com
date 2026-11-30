---
url: /mod/sudo.md
---
# x sudo

Wraps sudo/doas/su to run commands with elevated privileges while preserving

the user's PATH and environment variables in the privileged process.


::: tip Fallback order: prefers sudo, then doas, then su.
If sudo auth fails, prompts whether to retry with su.
:::

::: tip su vs sudo: su runs via `su <user> -s /bin/sh <script>`, requires the
root password (not your user password), defaults to root.

Use --suuser to specify a user; defaults to root if unset.
:::

::: tip Why x sudo over bare sudo: e.g. you installed jq via `x env use jq` under HOME,
`sudo jq` fails with "command not found" because sudo resets PATH.

`x sudo jq` works because PATH is preserved. Same for any software

installed under HOME (node, python, etc.).
:::


## Examples

Edit system hosts file with root privileges

```sh
x sudo vim /etc/hosts
```

Update package index (auto-selects sudo/doas/su)

```sh
x sudo apt update
```

Run as specific user using su

```sh
x sudo --suuser admin whoami
```

Execute x-cmd command with sudo (preserves PATH)

```sh
x sudo hostname set myhost
```

## Usage

```sh
x sudo <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | Command and arguments to run with elevated privileges |
