---
url: /mod/advise/man.md
---
# x advise man

Manage x-cmd/advise and bash/zsh-completion advise jso files

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | Show the list of completion commands supported by the current x-cmd/advise and completion |
| [x advise man update](#x-advise-man-update) | Check for updates for x-cmd/advise and completion package |
| [x advise man rm](#x-advise-man-rm) | Remove completion files specified in x-cmd/advise or bash/zsh-completion |
| [x advise man which](#x-advise-man-which) | Return the completion file path specified in x-cmd/advise or bash/zsh-completion |
| [x advise man load](#x-advise-man-load) | Load command completion using x-cmd/advise or bash/zsh-completion |


### x advise man ls

Show the list of completion commands supported by the current x-cmd/advise and completion



::: warning
If BASH_VERSION is less than 4.2, bash-completion cannot be used
:::


- **Usage**:

```sh
x advise man ls
```

### x advise man update

Check for updates for x-cmd/advise and completion package


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | Force update downloading x-cmd/advise package |
| [x advise man update completion](#x-advise-man-update-completion) | Force update downloading bash/zsh-completion package |
| [x advise man update all](#x-advise-man-update-all) | Force update downloading x-cmd/advise and bash/zsh-completion package |


### x advise man update x-cmd

Force update downloading x-cmd/advise package


- **Usage**:

```sh
x advise man update x-cmd
```

### x advise man update completion

Force update downloading bash/zsh-completion package


- **Usage**:

```sh
x advise man update completion
```

### x advise man update all

Force update downloading x-cmd/advise and bash/zsh-completion package


- **Usage**:

```sh
x advise man update all
```

### x advise man rm

Remove completion files specified in x-cmd/advise or bash/zsh-completion


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | Remove the completion file specified in x-cmd/advise |
| [x advise man rm completion](#x-advise-man-rm-completion) | Remove the completion file specified in bash/zsh-completion |


### x advise man rm x-cmd

Remove the completion file specified in x-cmd/advise


- **Usage**:

```sh
x advise man rm x-cmd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | x-cmd/advise completion file |


### x advise man rm completion

Remove the completion file specified in bash/zsh-completion


- **Usage**:

```sh
x advise man rm completion <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | bash/zsh-completion completion file |


### x advise man which

Return the completion file path specified in x-cmd/advise or bash/zsh-completion



::: warning
If BASH_VERSION is less than 4.2, bash-completion cannot be used
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | Return the completion file path specified in x-cmd/advise |
| [x advise man which completion](#x-advise-man-which-completion) | Return the completion file path specified in bash/zsh-completion |


### x advise man which x-cmd

Return the completion file path specified in x-cmd/advise


- **Usage**:

```sh
x advise man which x-cmd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | x-cmd/advise completion file |


### x advise man which completion

Return the completion file path specified in bash/zsh-completion



::: tip
Use `x advise man ls completion` to view which bash/zsh-completion commands have completion
:::


- **Usage**:

```sh
x advise man which completion <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | bash/zsh-completion completion file |


### x advise man load

Load command completion using x-cmd/advise or bash/zsh-completion



::: warning
If BASH_VERSION is less than 4.2, bash-completion cannot be used
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | Load command completion using x-cmd/advise |
| [x advise man load completion](#x-advise-man-load-completion) | Load command completion using bash/zsh-completion |
| [x advise man load all](#x-advise-man-load-all) | Load command completion using x-cmd/advise and bash/zsh-completion |


### x advise man load x-cmd

Load command completion using x-cmd/advise


- **Usage**:

```sh
x advise man load x-cmd <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | x-cmd/advise completion file |


### x advise man load completion

Load command completion using bash/zsh-completion


- **Usage**:

```sh
x advise man load completion
```

### x advise man load all

Load command completion using x-cmd/advise and bash/zsh-completion


- **Usage**:

```sh
x advise man load all
```