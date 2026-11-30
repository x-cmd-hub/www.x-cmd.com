---
url: /mod/docker/ubuntu.md
---
# x docker ubuntu

Ubuntu based application sandbox


::: tip
This feature is in an experimental testing phase. It may be unstable and subject to significant changes in future releases.
:::


## Examples

Run typeinc to test your typing speed and accuracy

```sh
xd ubu typeinc
```

Use Google's official gemini-cli tool to interact with the Gemini model via the command line

```sh
xd ubu --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Lookup ASN and routing information for bing.com

```sh
xd ubu asn -n bing.com
```

Analyze registration status and availability of multiple domains

```sh
xd ubu tldx x-cmd.com github.com xcmd-test.com
```

Run firework to enjoy beautiful fireworks in your terminal (uses cargo in container to fetch and build from firework-rs project)

```sh
xd ubu cargo/firework-rs:firework
```

Pipe ASCII character info in YAML format into yq for processing

```sh
x ascii --yml | xd ubu yq
```

## Usage

```sh
x docker ubuntu|ubu [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker ubuntu image](#x-docker-ubuntu-image) | Manage images created by "x docker ubuntu" (images prefixed with xub-) |
| [x docker ubuntu ps](#x-docker-ubuntu-ps) | View containers created by "x docker ubuntu" (those prefixed with xub-) |
| [x docker ubuntu fz](#x-docker-ubuntu-fz) | Interactive Docker management interface powered by fzf, allowing quick access to containers and images |
| [x docker ubuntu snap](#x-docker-ubuntu-snap) | Run the specified package. If the image is not available locally, it will be built automatically |


### x docker ubuntu image

Manage images created by "x docker ubuntu" (images prefixed with xub-)


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker ubuntu image ls](#x-docker-ubuntu-image-ls) | List images |
| [x docker ubuntu image exist](#x-docker-ubuntu-image-exist) | Check if a specific Docker image exists |
| [x docker ubuntu image id](#x-docker-ubuntu-image-id) | Retrieve the image ID of a specific Docker image |
| [x docker ubuntu image lsid](#x-docker-ubuntu-image-lsid) | List the image IDs of all local Docker images |


### x docker ubuntu image ls

List images


- **Usage**:

```sh
x docker ubuntu|ubu image|img ls
```

### x docker ubuntu image exist

Check if a specific Docker image exists


- **Examples**:

Check if image "alpine:latest" exists

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker ubuntu|ubu image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker ubuntu image id

Retrieve the image ID of a specific Docker image


- **Examples**:

Get the image ID of alpine:latest

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker ubuntu|ubu image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker ubuntu image lsid

List the image IDs of all local Docker images


- **Usage**:

```sh
x docker ubuntu|ubu image|img lsid
```

### x docker ubuntu ps

View containers created by "x docker ubuntu" (those prefixed with xub-)


- **Usage**:

```sh
x docker ubuntu|ubu ps
```

### x docker ubuntu fz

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
| [x docker ubuntu fz img](#x-docker-ubuntu-fz-img) | Interactively browse and select local Docker images for actions like run or remove |
| [x docker ubuntu fz ps](#x-docker-ubuntu-fz-ps) | Interactively list running containers and perform common actions like exec, stop, or inspect |


### x docker ubuntu fz img

Interactively browse and select local Docker images for actions like run or remove


- **Usage**:

```sh
x docker ubuntu|ubu fz img
```

### x docker ubuntu fz ps

Interactively list running containers and perform common actions like exec, stop, or inspect


- **Usage**:

```sh
x docker ubuntu|ubu fz ps
```

### x docker ubuntu snap

Run the specified package. If the image is not available locally, it will be built automatically


- **Usage**:

```sh
x docker ubuntu|ubu snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |
