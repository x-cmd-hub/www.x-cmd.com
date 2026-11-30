---
url: /mod/abox.md
---
# x abox

abox is a command-line tool for managing AI Agent Docker containers.

It provides the ability to quickly start, stop, and restart containers,

as well as interact with containers via tmux, ssh, exec, etc.

Suitable for local development and testing of AI programming agents (e.g., Claude Code, Codex, OpenCode).


::: tip Quick Start:
1. Start container: `x abox start`
2. Connect to container and open tmux session named claude: `x abox tmux :claude`
3. Stop container: `x abox stop`
:::


## Examples

Start default container (no SSH)

```sh
x abox start
```

Start container with SSH (random password)

```sh
x abox start --pass - --port 2222
```

Start named container with SSH key

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2222 -n mybox
```

Remove default container

```sh
x abox rm
```

List all abox containers

```sh
x abox ls
```

Connect to default container via tmux

```sh
x abox t
```

Start tmux session named 'claude' in container

```sh
x abox tmux :claude
```

Stop default container

```sh
x abox stop
```

Pause default container

```sh
x abox pause
```

Resume default container

```sh
x abox resume
```

Start interactive bash in default container

```sh
x abox cmdi bash
```

Clean up all abox containers and images

```sh
x abox clearall
```

Ensure the abox image exists (auto-rebuild if missing)

```sh
x abox prepare
```

Force-rebuild the abox image (cache bypassed)

```sh
x abox rebuild
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x abox start](/mod/abox/start.md) | Start a new abox container |
| [x abox stop](/mod/abox/stop.md) | Stop the specified abox container |
| [x abox restart](/mod/abox/restart.md) | Restart the specified abox container |
| [x abox pause](/mod/abox/pause.md) | Pause the specified abox container |
| [x abox resume](/mod/abox/resume.md) | Resume the specified abox container |
| [x abox rm](/mod/abox/rm.md) | Remove the specified abox container |
| [x abox ls](/mod/abox/ls.md) | List all abox containers |
| [x abox fz](/mod/abox/fz.md) | Interactively select abox containers using FZF |
| [x abox tmux](/mod/abox/tmux.md) | Connect to container via tmux |
| [x abox cmd](/mod/abox/cmd.md) | Execute command in container (non-interactive) |
| [x abox cmdi](/mod/abox/cmdi.md) | Execute command in container (interactive) |
| [x abox login](/mod/abox/login.md) | Login to container (start bash) |
| [x abox clearall](/mod/abox/clearall.md) | Stop and remove all abox containers and images |
| [x abox prepare](/mod/abox/prepare.md) | Ensure the abox image exists, rebuild if missing |
| [x abox rebuild](/mod/abox/rebuild.md) | Rebuild the abox image from ubuntu base, bypassing cache |
