---
url: /mod/webtop/image.md
---
# x webtop image

Managing the webtop image

## Examples

List all the local webtop images

```sh
x webtop img ls
```

Pull the Ubuntu KDE image for webtop

```sh
x webtop img pull ubuntu-kde
```

Delete the ubuntu-kde image for webtop

```sh
x webtop img rm ubuntu-kde
```

This script is used to refine the ubuntu-kde image. The refined image will be identified with the suffix "custom".

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | List the webtop images |
| [x webtop image pull](#x-webtop-image-pull) | Pulling the webtop image |
| [x webtop image rm](#x-webtop-image-rm) | Remove the webtop image |
| [x webtop image refit](#x-webtop-image-refit) | The webtop mirror needed adjustments, like installing specific fonts |


### x webtop image ls

List the webtop images


- **Usage**:

```sh
x webtop image|img ls
```

### x webtop image pull

Pulling the webtop image


- **Examples**:

Pull the Ubuntu KDE image for webtop

```sh
x webtop image pull ubuntu-kde
```

- **Usage**:

```sh
x webtop image|img pull <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop image |


### x webtop image rm

Remove the webtop image


- **Examples**:

Delete the ubuntu-kde image for webtop

```sh
x webtop image rm ubuntu-kde
```

- **Usage**:

```sh
x webtop image|img rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop image |


### x webtop image refit

The webtop mirror needed adjustments, like installing specific fonts


- **Examples**:

The agent.sh script was used to refine the ubuntu-kde image, and the resulting image was labeled with the suffix "agent" to identify it

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Usage**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop image |
| `#2` | Custom Identifiers |
