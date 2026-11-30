---
url: /mod/docker/refit.md
---
# x docker refit

Rebuild the specified Docker image

## Examples

Based on the Alpine image, create a local image named 'alpine-with-jq' that executes command `apk add jq` during build.

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Based on the Alpine image, create a local image named 'alpine-with-jq' that executes the `prepare.sh` script during build.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Based on the Ubuntu image, create a local image named 'ubuntu-with-nodejs' that executes command `apt install -y nodejs` during build.

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## Usage

```sh
x docker refit
```