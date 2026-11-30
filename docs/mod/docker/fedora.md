---
url: /mod/docker/fedora.md
---
# x docker fedora

Fedora based application sandbox


::: tip
This feature is in an experimental testing phase. It may be unstable and subject to significant changes in future releases.
:::


## Examples

Run typeinc to test your typing speed and accuracy

```sh
xd fed typeinc
```

Use Google's official gemini-cli tool to interact with the Gemini model via the command line

```sh
xd fed --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Lookup ASN and routing information for bing.com

```sh
xd fed asn -n bing.com
```

Analyze registration status and availability of multiple domains

```sh
xd fed tldx x-cmd.com github.com xcmd-test.com
```

Run firework to enjoy beautiful fireworks in your terminal (uses cargo in container to fetch and build from firework-rs project)

```sh
xd fed cargo/firework-rs:firework
```

Pipe ASCII character info in YAML format into yq for processing

```sh
x ascii --yml | xd fed yq
```

## Usage

```sh
x docker fedora|fed [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker fedora image](#x-docker-fedora-image) | Manage images created by "x docker fedora" (images prefixed with xfe-) |
| [x docker fedora ps](#x-docker-fedora-ps) | View containers created by "x docker fedora" (those prefixed with xfe-) |
| [x docker fedora fz](#x-docker-fedora-fz) | Interactive Docker management interface powered by fzf, allowing quick access to containers and images |
| [x docker fedora snap](#x-docker-fedora-snap) | Run the specified package. If the image is not available locally, it will be built automatically |


### x docker fedora image

Manage images created by "x docker fedora" (images prefixed with xfe-)


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker fedora image ls](#x-docker-fedora-image-ls) | List images |
| [x docker fedora image exist](#x-docker-fedora-image-exist) | Check if a specific Docker image exists |
| [x docker fedora image id](#x-docker-fedora-image-id) | Retrieve the image ID of a specific Docker image |
| [x docker fedora image lsid](#x-docker-fedora-image-lsid) | List the image IDs of all local Docker images |


### x docker fedora image ls

List images


- **Usage**:

```sh
x docker fedora|fed image|img ls
```

### x docker fedora image exist

Check if a specific Docker image exists


- **Examples**:

Check if image "alpine:latest" exists

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker fedora|fed image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker fedora image id

Retrieve the image ID of a specific Docker image


- **Examples**:

Get the image ID of alpine:latest

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker fedora|fed image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker fedora image lsid

List the image IDs of all local Docker images


- **Usage**:

```sh
x docker fedora|fed image|img lsid
```

### x docker fedora ps

View containers created by "x docker fedora" (those prefixed with xfe-)


- **Usage**:

```sh
x docker fedora|fed ps
```

### x docker fedora fz

Interactive Docker management interface powered by fzf, allowing quick access to containers and images



::: tip
- ctrl-w: Toggle preview line wrapping
- ctrl-r: Change preview size or hide it
- ctrl-s/tab: Switch view (images/containers)
- enter: Open action menu
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker fedora fz img](#x-docker-fedora-fz-img) | Interactively browse and select local Docker images for actions like run or remove |
| [x docker fedora fz ps](#x-docker-fedora-fz-ps) | Interactively list running containers and perform common actions like exec, stop, or inspect |


### x docker fedora fz img

Interactively browse and select local Docker images for actions like run or remove


- **Usage**:

```sh
x docker fedora|fed fz img
```

### x docker fedora fz ps

Interactively list running containers and perform common actions like exec, stop, or inspect


- **Usage**:

```sh
x docker fedora|fed fz ps
```

### x docker fedora snap

Run the specified package. If the image is not available locally, it will be built automatically


- **Usage**:

```sh
x docker fedora|fed snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |
