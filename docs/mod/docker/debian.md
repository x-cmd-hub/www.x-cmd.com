---
url: /mod/docker/debian.md
---
# x docker debian

Debian based application sandbox


::: tip
This feature is in an experimental testing phase. It may be unstable and subject to significant changes in future releases.
:::


## Examples

Run typeinc to test your typing speed and accuracy

```sh
xd deb typeinc
```

Use Google's official gemini-cli tool to interact with the Gemini model via the command line

```sh
xd deb --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Lookup ASN and routing information for bing.com

```sh
xd deb asn -n bing.com
```

Analyze registration status and availability of multiple domains

```sh
xd deb tldx x-cmd.com github.com xcmd-test.com
```

Run firework to enjoy beautiful fireworks in your terminal (uses cargo in container to fetch and build from firework-rs project)

```sh
xd deb cargo/firework-rs:firework
```

Pipe ASCII character info in YAML format into yq for processing

```sh
x ascii --yml | xd deb yq
```

## Usage

```sh
x docker debian|deb [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker debian image](#x-docker-debian-image) | Manage images created by "x docker debian" (images prefixed with xde-) |
| [x docker debian ps](#x-docker-debian-ps) | View containers created by "x docker debian" (those prefixed with xde-) |
| [x docker debian fz](#x-docker-debian-fz) | Interactive Docker management interface powered by fzf, allowing quick access to containers and images |
| [x docker debian snap](#x-docker-debian-snap) | Run the specified package. If the image is not available locally, it will be built automatically |


### x docker debian image

Manage images created by "x docker debian" (images prefixed with xde-)


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker debian image ls](#x-docker-debian-image-ls) | List images |
| [x docker debian image exist](#x-docker-debian-image-exist) | Check if a specific Docker image exists |
| [x docker debian image id](#x-docker-debian-image-id) | Retrieve the image ID of a specific Docker image |
| [x docker debian image lsid](#x-docker-debian-image-lsid) | List the image IDs of all local Docker images |


### x docker debian image ls

List images


- **Usage**:

```sh
x docker debian|deb image|img ls
```

### x docker debian image exist

Check if a specific Docker image exists


- **Examples**:

Check if image "alpine:latest" exists

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker debian|deb image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker debian image id

Retrieve the image ID of a specific Docker image


- **Examples**:

Get the image ID of alpine:latest

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker debian|deb image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker debian image lsid

List the image IDs of all local Docker images


- **Usage**:

```sh
x docker debian|deb image|img lsid
```

### x docker debian ps

View containers created by "x docker debian" (those prefixed with xde-)


- **Usage**:

```sh
x docker debian|deb ps
```

### x docker debian fz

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
| [x docker debian fz img](#x-docker-debian-fz-img) | Interactively browse and select local Docker images for actions like run or remove |
| [x docker debian fz ps](#x-docker-debian-fz-ps) | Interactively list running containers and perform common actions like exec, stop, or inspect |


### x docker debian fz img

Interactively browse and select local Docker images for actions like run or remove


- **Usage**:

```sh
x docker debian|deb fz img
```

### x docker debian fz ps

Interactively list running containers and perform common actions like exec, stop, or inspect


- **Usage**:

```sh
x docker debian|deb fz ps
```

### x docker debian snap

Run the specified package. If the image is not available locally, it will be built automatically


- **Usage**:

```sh
x docker debian|deb snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |
