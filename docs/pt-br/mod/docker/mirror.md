---
url: /pt-br/mod/docker/mirror.md
---
# x docker mirror

Configurar o espelho padrão e baixar imagens desta fonte ou de uma fonte especificada

## Exemplo

Definir "docker.m.daocloud.io" como o espelho padrão para baixar imagens

```sh
x docker mirror set "docker.m.daocloud.io"
```

Baixar a imagem do espelho padrão

```sh
x docker mirror pull hello-world
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Fornece um método para baixar imagens da fonte de imagens sem modificar o daemon do Docker. |
| [x docker mirror set](#x-docker-mirror-set) | Definir o espelho padrão para baixar imagens |
| [x docker mirror unset](#x-docker-mirror-unset) | Remover o espelho |
| [x docker mirror get](#x-docker-mirror-get) | Obter o espelho padrão atualmente definido |


### x docker mirror pull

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
x docker mirror pull [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da imagem |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | URL do espelho |


### x docker mirror set

Definir o espelho padrão para baixar imagens


- **Uso**:

```sh
x docker mirror set
```

### x docker mirror unset

Remover o espelho


- **Uso**:

```sh
x docker mirror unset
```

### x docker mirror get

Obter o espelho padrão atualmente definido


- **Uso**:

```sh
x docker mirror get
```