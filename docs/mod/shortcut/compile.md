---
url: /mod/shortcut/compile.md
---
# x shortcut compile

Compile shortcut configuration to shell-specific code files

## Examples

Compile shortcuts to bash alias code

```sh
x shortcut compile bash
```

Compile shortcuts to zsh alias code

```sh
x shortcut compile zsh
```

Compile shortcuts to fish alias code

```sh
x shortcut compile fish
```

Compile shortcuts to nu alias code

```sh
x shortcut compile nu
```

Compile shortcuts to xonsh alias code

```sh
x shortcut compile xonsh
```

Compile shortcuts to elvish alias code

```sh
x shortcut compile elvish
```

Compile shortcuts to all supported shells

```sh
x shortcut compile all
```

## Usage

```sh
x shortcut compile <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Shell name or 'all'<br>`all` &#124; `bash` &#124; `zsh` &#124; `posixshell` &#124; `fish` ... |
