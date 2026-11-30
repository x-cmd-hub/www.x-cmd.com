---
url: /mod/mirror/docker.md
---
# x mirror docker

setting the docker mirror

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | Provide a method to download images from the image source without modifying the Docker Daemon. |
| [x mirror docker set](#x-mirror-docker-set) | Setting the default mirror for pull image |
| [x mirror docker unset](#x-mirror-docker-unset) | Unset mirror |
| [x mirror docker get](#x-mirror-docker-get) | Get the currently set default mirror |


### x mirror docker pull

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
x mirror docker pull [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | image path |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | mirror url |


### x mirror docker set

Setting the default mirror for pull image


- **Usage**:

```sh
x mirror docker set
```

### x mirror docker unset

Unset mirror


- **Usage**:

```sh
x mirror docker unset
```

### x mirror docker get

Get the currently set default mirror


- **Usage**:

```sh
x mirror docker get
```