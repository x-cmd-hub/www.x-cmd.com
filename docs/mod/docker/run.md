---
url: /mod/docker/run.md
---
# x docker run

Create and run a new container from an image

## Usage

```sh
x docker run [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | image |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--dind` | The container was mounted with `/var/run/docker.sock`, granting it control over the Docker daemon. |
| `--pwd` | Current directory was mounted to the container's `/p` directory. |
| `--home` | Home directory was mounted to the container's `/h` directory. |
| `-x` | Install x-cmd in a new container |
