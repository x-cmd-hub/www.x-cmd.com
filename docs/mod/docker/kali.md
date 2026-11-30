---
url: /mod/docker/kali.md
---
# x docker kali

Kali based application sandbox


::: tip
This feature is in an experimental testing phase. It may be unstable and subject to significant changes in future releases.
:::


## Examples

Run typeinc to test your typing speed and accuracy

```sh
xd kal typeinc
```

Use Google's official gemini-cli tool to interact with the Gemini model via the command line

```sh
xd kal --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Lookup ASN and routing information for bing.com

```sh
xd kal asn -n bing.com
```

Analyze registration status and availability of multiple domains

```sh
xd kal tldx x-cmd.com github.com xcmd-test.com
```

Run firework to enjoy beautiful fireworks in your terminal (uses cargo in container to fetch and build from firework-rs project)

```sh
xd kal cargo/firework-rs:firework
```

Pipe ASCII character info in YAML format into yq for processing

```sh
x ascii --yml | xd kal yq
```

## Usage

```sh
x docker kali|kal [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker kali image](#x-docker-kali-image) | Manage images created by "x docker kali" (images prefixed with xka-) |
| [x docker kali ps](#x-docker-kali-ps) | View containers created by "x docker kali" (those prefixed with xka-) |
| [x docker kali fz](#x-docker-kali-fz) | Interactive Docker management interface powered by fzf, allowing quick access to containers and images |
| [x docker kali snap](#x-docker-kali-snap) | Run the specified package. If the image is not available locally, it will be built automatically |


### x docker kali image

Manage images created by "x docker kali" (images prefixed with xka-)


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker kali image ls](#x-docker-kali-image-ls) | List images |
| [x docker kali image exist](#x-docker-kali-image-exist) | Check if a specific Docker image exists |
| [x docker kali image id](#x-docker-kali-image-id) | Retrieve the image ID of a specific Docker image |
| [x docker kali image lsid](#x-docker-kali-image-lsid) | List the image IDs of all local Docker images |


### x docker kali image ls

List images


- **Usage**:

```sh
x docker kali|kal image|img ls
```

### x docker kali image exist

Check if a specific Docker image exists


- **Examples**:

Check if image "alpine:latest" exists

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker kali|kal image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker kali image id

Retrieve the image ID of a specific Docker image


- **Examples**:

Get the image ID of alpine:latest

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker kali|kal image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker kali image lsid

List the image IDs of all local Docker images


- **Usage**:

```sh
x docker kali|kal image|img lsid
```

### x docker kali ps

View containers created by "x docker kali" (those prefixed with xka-)


- **Usage**:

```sh
x docker kali|kal ps
```

### x docker kali fz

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
| [x docker kali fz img](#x-docker-kali-fz-img) | Interactively browse and select local Docker images for actions like run or remove |
| [x docker kali fz ps](#x-docker-kali-fz-ps) | Interactively list running containers and perform common actions like exec, stop, or inspect |


### x docker kali fz img

Interactively browse and select local Docker images for actions like run or remove


- **Usage**:

```sh
x docker kali|kal fz img
```

### x docker kali fz ps

Interactively list running containers and perform common actions like exec, stop, or inspect


- **Usage**:

```sh
x docker kali|kal fz ps
```

### x docker kali snap

Run the specified package. If the image is not available locally, it will be built automatically


- **Usage**:

```sh
x docker kali|kal snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |
