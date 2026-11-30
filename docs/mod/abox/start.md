---
url: /mod/abox/start.md
---
# x abox start

Start a new abox container


::: tip If no container name is specified, "abox-0" is used by default.
When using --pass or --key, --port is required.
:::


## Examples

Start container with SSH public key and port mapping

```sh
x abox start --key <ssh-pubkey-file> --port 2222
```

Remove default container

```sh
x abox rm
```

Start default container (no SSH)

```sh
x abox start
```

Start container with random password and connect via SSH (see startup output for password)

```sh
x abox start --pass - --port 2222 && ssh -p 2222 ai@localhost
```

Start container named mybox with SSH public key and connect using the corresponding private key

```sh
x abox start --key ~/.ssh/id_rsa.pub --port 2223 -n mybox && ssh -p 2223 -i ~/.ssh/id_rsa ai@localhost
```

Start container sharing host Docker (docker commands work directly inside the container)

```sh
x abox start --dind
```

## Usage

```sh
x abox start [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--key` |  | SSH public key file path (requires --port) |
| `--pass` |  | SSH password (requires --port, use "-" to auto-generate random password) |
| `--port`, `-p` |  | SSH port mapping (host port) |
| `--name`, `-n` |  | Container name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--dind` | Mount the host Docker socket so the host Docker is usable inside the container (same as x docker run --dind) |
