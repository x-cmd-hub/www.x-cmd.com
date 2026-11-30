---
url: /es/mod/docker/refit.md
---
# x docker refit

Reconstruir la imagen de Docker especificada

## Ejemplos

Basado en la imagen Alpine, crear una imagen local llamada 'alpine-with-jq' que ejecute el comando `apk add jq` durante la compilación.

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Basado en la imagen Alpine, crear una imagen local llamada 'alpine-with-jq' que ejecute el script `prepare.sh` durante la compilación.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Basado en la imagen Ubuntu, crear una imagen local llamada 'ubuntu-with-nodejs' que ejecute el comando `apt install -y nodejs` durante la compilación.

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## Uso

```sh
x docker refit
```