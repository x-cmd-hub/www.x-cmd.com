---
url: /mod/docker/alpine.md
---
# x docker alpine

Alpine based application sandbox


::: info Main Objectives:
- Rapid Application Execution: To quickly run nearly 30,000 applications available in the Alpine apk package manager, as well as a vast number of applications from ecosystems like Go, Rust, Node/Deno/Bun, and pip. The first run will build a local image on demand, while subsequent runs will use the cache, improving efficiency.
- Application Sandboxing: To provide an isolated runtime environment, ensuring application security and preventing impact on the host system.



Future Plans:
- Adapt to container runtimes such as Podman
- Integrate tools like x-cmd, pixi, adsf, and pkgx in a suitable manner to expand functionality
:::

::: tip
This feature is in an experimental testing phase. It may be unstable and subject to significant changes in future releases.
:::


## Examples

Run typeinc to test your typing speed and accuracy

```sh
xd alp typeinc
```

Use Google's official gemini-cli tool to interact with the Gemini model via the command line

```sh
xd alp --pwd -e GEMINI_API_KEY="YOUR_API_KEY" gemini
```

Lookup ASN and routing information for bing.com

```sh
xd alp asn -n bing.com
```

Analyze registration status and availability of multiple domains

```sh
xd alp tldx x-cmd.com github.com xcmd-test.com
```

Run firework to enjoy beautiful fireworks in your terminal (uses cargo in container to fetch and build from firework-rs project)

```sh
xd alp cargo/firework-rs:firework
```

Pipe ASCII character info in YAML format into yq for processing

```sh
x ascii --yml | xd alp yq
```

## Usage

```sh
x docker alpine|alp [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker alpine image](#x-docker-alpine-image) | Manage images created by "x docker alpine" (images prefixed with xal-) |
| [x docker alpine ps](#x-docker-alpine-ps) | View containers created by "x docker alpine" (those prefixed with xal-) |
| [x docker alpine fz](#x-docker-alpine-fz) | Interactive Docker management interface powered by fzf, allowing quick access to containers and images |
| [x docker alpine snap](#x-docker-alpine-snap) | Run the specified package. If the image is not available locally, it will be built automatically |


### x docker alpine image

Manage images created by "x docker alpine" (images prefixed with xal-)


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker alpine image ls](#x-docker-alpine-image-ls) | List images |
| [x docker alpine image exist](#x-docker-alpine-image-exist) | Check if a specific Docker image exists |
| [x docker alpine image id](#x-docker-alpine-image-id) | Retrieve the image ID of a specific Docker image |
| [x docker alpine image lsid](#x-docker-alpine-image-lsid) | List the image IDs of all local Docker images |


### x docker alpine image ls

List images


- **Usage**:

```sh
x docker alpine|alp image|img ls
```

### x docker alpine image exist

Check if a specific Docker image exists


- **Examples**:

Check if image "alpine:latest" exists

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker alpine|alp image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker alpine image id

Retrieve the image ID of a specific Docker image


- **Examples**:

Get the image ID of alpine:latest

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker alpine|alp image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker alpine image lsid

List the image IDs of all local Docker images


- **Usage**:

```sh
x docker alpine|alp image|img lsid
```

### x docker alpine ps

View containers created by "x docker alpine" (those prefixed with xal-)


- **Usage**:

```sh
x docker alpine|alp ps
```

### x docker alpine fz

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
| [x docker alpine fz img](#x-docker-alpine-fz-img) | Interactively browse and select local Docker images for actions like run or remove |
| [x docker alpine fz ps](#x-docker-alpine-fz-ps) | Interactively list running containers and perform common actions like exec, stop, or inspect |


### x docker alpine fz img

Interactively browse and select local Docker images for actions like run or remove


- **Usage**:

```sh
x docker alpine|alp fz img
```

### x docker alpine fz ps

Interactively list running containers and perform common actions like exec, stop, or inspect


- **Usage**:

```sh
x docker alpine|alp fz ps
```

### x docker alpine snap

Run the specified package. If the image is not available locally, it will be built automatically


- **Usage**:

```sh
x docker alpine|alp snap <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Available commands of the software |
