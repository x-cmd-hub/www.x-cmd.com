---
url: /mod/claude/attribution.md
---
# x claude attribution

Manage AI-generated content attribution configuration

## Examples

Set default AI attribution message

```sh
x claude attr use
```

Set the default attribution to the specified Co-Authored-By message

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

Set default AI attribution message globally

```sh
x claude attr use -g
```

Display current attribution configuration

```sh
x claude attr cat
```

Display global attribution configuration

```sh
x claude attr cat -g
```

Remove attribution configuration

```sh
x claude attr rm
```

Remove global attribution configuration

```sh
x claude attr rm -g
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | Set commit attribution message |
| [x claude attribution rm](#x-claude-attribution-rm) | Remove commit attribution configuration |
| [x claude attribution cat](#x-claude-attribution-cat) | Display current attribution configuration file |


### x claude attribution use

Set commit attribution message


- **Usage**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | Specify co-author name |
| `--msg` |  |  |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-g`, `--global` | Set attribution in global user environment |


### x claude attribution rm

Remove commit attribution configuration


- **Usage**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-g`, `--global` | Remove attribution from global user environment |


### x claude attribution cat

Display current attribution configuration file


- **Usage**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-g`, `--global` | Display attribution from global user environment |
