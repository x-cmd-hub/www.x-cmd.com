---
url: /pt-br/mod/mirror/docker.md
---
# x mirror docker

Configurar o espelho do docker para docker

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mirror docker pull](#x-mirror-docker-pull) | Fornece um método para baixar imagens da fonte de imagens sem modificar o daemon do Docker. |
| [x mirror docker set](#x-mirror-docker-set) | Definir o espelho padrão para baixar imagens |
| [x mirror docker unset](#x-mirror-docker-unset) | Remover o espelho |
| [x mirror docker get](#x-mirror-docker-get) | Obter o espelho padrão atualmente definido |


### x mirror docker pull

Fornece um método para baixar imagens da fonte de imagens sem modificar o daemon do Docker.



::: info Princípio: primeiro baixe a imagem de um site espelho e depois modifique a tag (por exemplo, baixe codeberg.org/x-cmd/alpine:latest e depois mude para alpine:latest).
Se precisar modificar o proxy do Docker e a fonte de imagens, use `x docker daemon proxy` ou `x docker daemon mirror`.
:::


- **Exemplo**:

Baixa a imagem kali-rolling:latest a partir de codeberg.org/x-cmd

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Define o espelho do Docker como https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Define "docker.m.daocloud.io" como espelho padrão para `x docker mirror pull`; esta configuração afeta apenas `x docker mirror pull`

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Uso**:

```sh
x mirror docker pull [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da imagem |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | URL do espelho |


### x mirror docker set

Definir o espelho padrão para baixar imagens


- **Uso**:

```sh
x mirror docker set
```

### x mirror docker unset

Remover o espelho


- **Uso**:

```sh
x mirror docker unset
```

### x mirror docker get

Obter o espelho padrão atualmente definido


- **Uso**:

```sh
x mirror docker get
```