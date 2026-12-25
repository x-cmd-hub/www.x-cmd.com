---
url: /pt-pt/mod/docker/mirror.md
---
# x docker mirror

Configurar o espelho predefinido e descarregar imagens desta fonte ou de uma fonte especificada

## Exemplos

Definir "docker.m.daocloud.io" como o espelho predefinido para descarregar imagens

```sh
x docker mirror set "docker.m.daocloud.io"
```

Descarregar a imagem do espelho predefinido

```sh
x docker mirror pull hello-world
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x docker mirror pull](#x-docker-mirror-pull) | Fornece um método para descarregar imagens da fonte de imagens sem modificar o daemon do Docker. |
| [x docker mirror set](#x-docker-mirror-set) | Definir o espelho predefinido para descarregar imagens |
| [x docker mirror unset](#x-docker-mirror-unset) | Remover o espelho |
| [x docker mirror get](#x-docker-mirror-get) | Obter o espelho predefinido atualmente definido |


### x docker mirror pull

Fornece um método para descarregar imagens da fonte de imagens sem modificar o daemon do Docker.



::: info Princípio: primeiro descarrega a imagem de um site espelho e depois modifica a tag (por exemplo, descarrega codeberg.org/x-cmd/alpine:latest e depois muda para alpine:latest).
Se precisares de modificar o proxy do Docker e a fonte de imagens, usa `x docker daemon proxy` ou `x docker daemon mirror`.
:::


- **Exemplos**:

Descarrega a imagem kali-rolling:latest a partir de codeberg.org/x-cmd

```sh
x docker mirror pull -m codeberg.org/x-cmd kali-rolling:latest
```

Define o espelho do Docker como https://docker.m.daocloud.io

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Define "docker.m.daocloud.io" como espelho predefinido para `x docker mirror pull`; esta configuração afeta apenas `x docker mirror pull`

```sh
x docker mirror set "docker.m.daocloud.io"
```

- **Utilização**:

```sh
x docker mirror pull [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da imagem |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--mirror`, `-m` |  | URL do espelho |


### x docker mirror set

Definir o espelho predefinido para descarregar imagens


- **Utilização**:

```sh
x docker mirror set
```

### x docker mirror unset

Remover o espelho


- **Utilização**:

```sh
x docker mirror unset
```

### x docker mirror get

Obter o espelho predefinido atualmente definido


- **Utilização**:

```sh
x docker mirror get
```