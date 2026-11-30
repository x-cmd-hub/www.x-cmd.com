---
url: /mod/advise/autoload.md
---
# x advise autoload

Manage the auto-load mode for x-cmd command completions


::: tip auto: Automatic loading (default). Before loading 'x-cmd/advise' and 'bash/zsh-completion', it checks if 'bash/zsh-completion' and 'carapace' are already loaded to avoid overwriting by 'x-cmd' completions.
all: Loads all completions, including 'x-cmd' commands, as well as 'x-cmd/advise' and 'bash/zsh-completion'.

x: Only loads 'x-cmd' command completions without loading 'x-cmd/advise' and 'bash/zsh-completion'.

never: Disables all 'x-cmd' command completion functionalities.
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | Get the current auto-load mode (default is auto) |
| [x advise autoload set](#x-advise-autoload-set) | Set the current auto-load mode |


### x advise autoload get

Get the current auto-load mode (default is auto)


- **Usage**:

```sh
x advise autoload get
```

### x advise autoload set

Set the current auto-load mode


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | Automatic loading (default). Before loading 'x-cmd/advise' and 'bash/zsh-completion', it checks if 'bash/zsh-completion' and 'carapace' are already loaded to avoid overwriting by 'x-cmd' completions |
| [x advise autoload set all](#x-advise-autoload-set-all) | Loads all completions, including 'x-cmd' commands, as well as 'x-cmd/advise' and 'bash/zsh-completion' |
| [x advise autoload set x](#x-advise-autoload-set-x) | Only loads 'x-cmd' command completions without loading 'x-cmd/advise' and 'bash/zsh-completion' |
| [x advise autoload set never](#x-advise-autoload-set-never) | Disables all 'x-cmd' command completion functionalities |


### x advise autoload set auto

Automatic loading (default). Before loading 'x-cmd/advise' and 'bash/zsh-completion', it checks if 'bash/zsh-completion' and 'carapace' are already loaded to avoid overwriting by 'x-cmd' completions


- **Usage**:

```sh
x advise autoload set auto
```

### x advise autoload set all

Loads all completions, including 'x-cmd' commands, as well as 'x-cmd/advise' and 'bash/zsh-completion'


- **Usage**:

```sh
x advise autoload set all
```

### x advise autoload set x

Only loads 'x-cmd' command completions without loading 'x-cmd/advise' and 'bash/zsh-completion'


- **Usage**:

```sh
x advise autoload set x
```

### x advise autoload set never

Disables all 'x-cmd' command completion functionalities


- **Usage**:

```sh
x advise autoload set never
```