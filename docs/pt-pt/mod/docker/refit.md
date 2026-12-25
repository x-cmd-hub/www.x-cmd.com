---
url: /pt-pt/mod/docker/refit.md
---
# x docker refit

Reconstruir a imagem Docker especificada

## Exemplos

Com base na imagem Alpine, criar uma imagem local chamada 'alpine-with-jq' que executa o comando `apk add jq` durante a compilação.

```sh
x docker refit --from alpine --to alpine-with-jq -- apk add jq
```

Com base na imagem Alpine, criar uma imagem local chamada 'alpine-with-jq' que executa o script `prepare.sh` durante a compilação.

```sh
x docker refit --from alpine --to alpine-with-jq prepare.sh
```

Com base na imagem Ubuntu, criar uma imagem local chamada 'ubuntu-with-nodejs' que executa o comando `apt install -y nodejs` durante a compilação.

```sh
x docker refit --from ubuntu --to ubuntu-with-nodejs -- apt install -y nodejs
```

## Utilização

```sh
x docker refit
```