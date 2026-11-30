---
url: /mod/docker/fz.md
---
# x docker fz

Interactive Docker management interface powered by fzf, allowing quick access to containers and images


::: tip
- ctrl-w: Toggle preview line wrapping
- ctrl-r: Change preview size or hide it
- ctrl-s/tab: Switch view (images/containers)
- enter: Open action menu
:::


## Examples

Open an interactive interface to browse and manage running containers

```sh
x docker fz
```

Open an interactive interface to view local images and perform actions like remove or run

```sh
x docker fz img
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker fz img](#x-docker-fz-img) | Interactively browse and select local Docker images for actions like run or remove |
| [x docker fz ps](#x-docker-fz-ps) | Interactively list running containers and perform common actions like exec, stop, or inspect |


### x docker fz img

Interactively browse and select local Docker images for actions like run or remove


- **Usage**:

```sh
x docker fz img
```

### x docker fz ps

Interactively list running containers and perform common actions like exec, stop, or inspect


- **Usage**:

```sh
x docker fz ps
```