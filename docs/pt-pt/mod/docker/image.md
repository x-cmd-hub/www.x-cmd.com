---
url: /pt-pt/mod/docker/image.md
---
# x docker image

Gerir imagens

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker image ls](#x-docker-image-ls) | Listar imagens |
| [x docker image exist](#x-docker-image-exist) | Verificar se uma imagem Docker específica existe |
| [x docker image id](#x-docker-image-id) | Obter o ID da imagem de uma imagem Docker específica |
| [x docker image lsid](#x-docker-image-lsid) | Listar os IDs de imagem de todas as imagens Docker locais |


### x docker image ls

Listar imagens


- **Utilização**:

```sh
x docker image|img ls
```

### x docker image exist

Verificar se uma imagem Docker específica existe


- **Exemplos**:

Verificar se a imagem "alpine:latest" existe

```sh
x docker image exist alpine:latest
```

- **Utilização**:

```sh
x docker image|img exist <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker image id

Obter o ID da imagem de uma imagem Docker específica


- **Exemplos**:

Obter o ID da imagem alpine:latest

```sh
x docker image id alpine:latest
```

- **Utilização**:

```sh
x docker image|img id <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da imagem (ex.: alpine:latest). Se não for indicada nenhuma tag, a predefinição é "latest". |


### x docker image lsid

Listar os IDs de imagem de todas as imagens Docker locais


- **Utilização**:

```sh
x docker image|img lsid
```