---
url: /mod/docker.md
---
# x docker

A wrapper around native Docker commands powered by x-cmd, offering interactive UIs and shortcut commands to simplify container and image management for improved developer and DevOps workflows.


::: tip
The interactive environment has a default alias set as `alias xd='x docker'`
:::


## Examples

Pull the ubuntu image from ECR

```sh
x docker ecpull ubuntu
```

Start a new container and install x-cmd, but will not change the rc file, x-cmd is not started by default, you need to manually execute `x-cmd`

```sh
x docker run -x [OPTIONS] <IMAGE>
```

Install x-cmd in a running container, and execute the command, it will try to change the rc file

```sh
x docker exec -x [OPTIONS] <CONTAINER> <COMMAND>
```

Interactive Docker management interface powered by fzf, allowing quick access to containers and images

```sh
xd fz
```

Pull the alpine image from ECR

```sh
x docker ecpull alpine
```

Run typeinc to test your typing speed and accuracy

```sh
xd alp typeinc
```

Lookup ASN and routing information for bing.com

```sh
xd alp asn -n bing.com
```

Pipe ASCII output as YAML stream to yq running inside a container

```sh
x ascii --yml | xd alp yq
```

## Usage

```sh
x docker [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `docker` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker lz](/mod/docker/lz.md) | Manage Docker containers, images, networks, and more via the lazydocker TUI |
| [x docker fz](/mod/docker/fz.md) | Interactive Docker management interface powered by fzf, allowing quick access to containers and images |
| [x docker alpine](/mod/docker/alpine.md) | Alpine based application sandbox |
| [x docker ubuntu](/mod/docker/ubuntu.md) | Ubuntu based application sandbox |
| [x docker kali](/mod/docker/kali.md) | Kali based application sandbox |
| [x docker debian](/mod/docker/debian.md) | Debian based application sandbox |
| [x docker fedora](/mod/docker/fedora.md) | Fedora based application sandbox |
| [x docker daemon](/mod/docker/daemon.md) | Manages the Docker daemon, allowing configuration of proxies, registry sources, and restarts. |
| [x docker mirror](/mod/docker/mirror.md) | Configure the default mirror and pull images from either this source or a specified one |
| [x docker setup](/mod/docker/setup.md) | Inject x-cmd into docker container |
| [x docker refit](/mod/docker/refit.md) | Rebuild the specified Docker image |
| [x docker snap](/mod/docker/snap.md) | Run the specified package. If the image is not available locally, it will be built automatically |
| [x docker snapx](/mod/docker/snapx.md) | Interactively enter a specified container and run a command. |
| [x docker image](/mod/docker/image.md) | Manage images |
| [x docker images](/mod/docker/images.md) | List images |
| [x docker ecpull](/mod/docker/ecpull.md) | Pull Docker base images from Amazon ECR |
| [x docker container](/mod/docker/container.md) | Manage containers |
| [x docker ps](/mod/docker/ps.md) | List containers |
| [x docker run](/mod/docker/run.md) | Create and run a new container from an image |
| [x docker exec](/mod/docker/exec.md) | Execute a command in a running container |
| [x docker network](/mod/docker/network.md) | Manage networks |
| [x docker info](/mod/docker/info.md) | Display system-wide information |
| [x docker init](/mod/docker/init.md) | Initialize Docker module configuration through interactive prompts |
| [x docker cfg](/mod/docker/cfg.md) | Manage configuration files and preferences related to the Docker module |
| [x docker cur](/mod/docker/cur.md) | Manage default values for the current Docker session |
