---
url: /mod/docker/mirror.md
---
# x docker mirror

Configure the default mirror and pull images from either this source or a specified one

## Examples

Set "docker.m.daocloud.io" as the default mirror for pull image

```sh
x docker mirror set "docker.m.daocloud.io"
```

Pull the image from the default mirror

```sh
x docker mirror pull hello-world
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Provide a method to download images from the image source without modifying the Docker Daemon. |
| [x docker mirror set](#x-docker-mirror-set) | Setting the default mirror for pull image |
| [x docker mirror unset](#x-docker-mirror-unset) | Unset mirror |
| [x docker mirror get](#x-docker-mirror-get) | Get the currently set default mirror |


### x docker mirror pull

Provide a method to download images from the image source without modifying the Docker Daemon.



::: info Principle: First, download the image from a mirror site, then modify the tag (for example, download codeberg.org/x-cmd/alpine:latest, then change it to alpine:latest).
If you need to modify the Docker proxy and image source, you can use `x docker daemon proxy` or `x docker daemon mirror`.
:::


- **Examples**:

Pull the image kali-rolling:latest from the codeberg.org/x-cmd

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Set the docker mirror to https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Set "docker.m.daocloud.io" as the default mirror for `x docker mirror pull`

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Usage**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | image path |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | mirror url |


### x docker mirror set

Setting the default mirror for pull image


- **Usage**:

```sh
x docker mirror set
```

### x docker mirror unset

Unset mirror


- **Usage**:

```sh
x docker mirror unset
```

### x docker mirror get

Get the currently set default mirror


- **Usage**:

```sh
x docker mirror get
```