---
url: /pt-br/mod/webtop/image.md
---
# x webtop image

Gerenciamento da imagem webtop

## Exemplo

Listar todas as imagens locais do webtop

```sh
x webtop img ls
```

Baixar a imagem do Ubuntu KDE para o webtop

```sh
x webtop img pull ubuntu-kde
```

Excluir a imagem ubuntu-kde do webtop

```sh
x webtop img rm ubuntu-kde
```

Este script é usado para refinar a imagem ubuntu-kde. A imagem refinada será identificada pelo sufixo "custom".

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | Listar as imagens do webtop |
| [x webtop image pull](#x-webtop-image-pull) | Baixar a imagem do webtop |
| [x webtop image rm](#x-webtop-image-rm) | Remover a imagem do webtop |
| [x webtop image refit](#x-webtop-image-refit) | A imagem do webtop precisou de ajustes, como instalar fontes específicas |


### x webtop image ls

Listar as imagens do webtop


- **Uso**:

```sh
x webtop image|img ls
```

### x webtop image pull

Baixar a imagem do webtop


- **Exemplo**:

Baixar a imagem do Ubuntu KDE para o webtop

```sh
x webtop image pull ubuntu-kde
```

- **Uso**:

```sh
x webtop image|img pull <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem do webtop |


### x webtop image rm

Remover a imagem do webtop


- **Exemplo**:

Excluir a imagem ubuntu-kde do webtop

```sh
x webtop image rm ubuntu-kde
```

- **Uso**:

```sh
x webtop image|img rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem do webtop |


### x webtop image refit

A imagem do webtop precisou de ajustes, como instalar fontes específicas


- **Exemplo**:

O script agent.sh foi usado para refinar a imagem ubuntu-kde e a imagem resultante foi rotulada com o sufixo "agent" para identificá-la

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Uso**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem do webtop |
| `#2` | Identificadores personalizados |
