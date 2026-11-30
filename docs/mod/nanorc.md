---
url: /mod/nanorc.md
---
# x nanorc

One-click setup for nano syntax highlighting (126 file types) and recommended settings. Quick enable, update, or remove


::: tip Command aliases for quick input:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## Examples

Setup nano editor with syntax highlighting

```sh
x nanorc setup
```

Remove nano configuration

```sh
x nanorc tdown
```

List installed syntax files

```sh
x nanorc ls
```

Update syntax files to latest

```sh
x nanorc update
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | Setup nano syntax highlighting and configuration |
| [x nanorc tdown](#x-nanorc-tdown) | Remove nano configuration and syntax highlighting files |
| [x nanorc update](#x-nanorc-update) | Update nano syntax highlighting files to latest version |
| [x nanorc ls](#x-nanorc-ls) | List installed nano syntax highlighting files |
| [x nanorc status](#x-nanorc-status) | Show nano configuration status and content |


### x nanorc setup

Setup nano syntax highlighting and configuration


- **Examples**:

Download and configure nano syntax highlighting files

```sh
x nanorc setup
```

- **Usage**:

```sh
x nanorc setup
```

### x nanorc tdown

Remove nano configuration and syntax highlighting files


- **Examples**:

Clean up all nano configuration files installed by setup

```sh
x nanorc tdown
```

- **Usage**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

Update nano syntax highlighting files to latest version


- **Examples**:

Download latest syntax highlighting files

```sh
x nanorc update
```

- **Usage**:

```sh
x nanorc update
```

### x nanorc ls

List installed nano syntax highlighting files


- **Examples**:

Show all installed nanorc files

```sh
x nanorc ls
```

- **Usage**:

```sh
x nanorc ls
```

### x nanorc status

Show nano configuration status and content


- **Examples**:

Display ~/.nanorc status and whether x-cmd style is enabled

```sh
x nanorc status
```

- **Usage**:

```sh
x nanorc status
```