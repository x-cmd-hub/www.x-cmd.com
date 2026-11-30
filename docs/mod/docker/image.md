---
url: /mod/docker/image.md
---
# x docker image

Manage images

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | List images |
| [x docker image exist](#x-docker-image-exist) | Check if a specific Docker image exists |
| [x docker image id](#x-docker-image-id) | Retrieve the image ID of a specific Docker image |
| [x docker image lsid](#x-docker-image-lsid) | List the image IDs of all local Docker images |


### x docker image ls

List images


- **Usage**:

```sh
x docker image|img ls
```

### x docker image exist

Check if a specific Docker image exists


- **Examples**:

Check if image "alpine:latest" exists

```sh
x docker image exist alpine:latest
```

- **Usage**:

```sh
x docker image|img exist <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker image id

Retrieve the image ID of a specific Docker image


- **Examples**:

Get the image ID of alpine:latest

```sh
x docker image id alpine:latest
```

- **Usage**:

```sh
x docker image|img id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Image name (e.g., alpine:latest). If no tag is given, defaults to "latest". |


### x docker image lsid

List the image IDs of all local Docker images


- **Usage**:

```sh
x docker image|img lsid
```