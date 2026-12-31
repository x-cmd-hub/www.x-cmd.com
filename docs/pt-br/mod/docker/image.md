---
url: /pt-br/mod/docker/image.md
---
# x docker image

Gerenciar imagens

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | Listar imagens |
| [x docker image exist](#x-docker-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker image id](#x-docker-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker image lsid](#x-docker-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker image ls

Listar imagens


- **Uso**:

```sh
x docker image|img ls
```

### x docker image exist

Verificar se uma imagem Docker específica existe


- **Exemplo**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Uso**:

```sh
x docker image|img exist <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplo**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Uso**:

```sh
x docker image|img id <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se nenhuma tag for informada, o padrão é "latest". |


### x docker image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Uso**:

```sh
x docker image|img lsid
```