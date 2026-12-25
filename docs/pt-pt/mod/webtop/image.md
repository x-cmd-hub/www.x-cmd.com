---
url: /pt-pt/mod/webtop/image.md
---
# x webtop image

Gestão da imagem webtop

## Exemplos

Listar todas as imagens locais do webtop

```sh
x webtop img ls
```

Descarregar a imagem do Ubuntu KDE para o webtop

```sh
x webtop img pull ubuntu-kde
```

Eliminar a imagem ubuntu-kde do webtop

```sh
x webtop img rm ubuntu-kde
```

Este script serve para refinar a imagem ubuntu-kde. A imagem refinada será identificada pelo sufixo "custom".

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | Listar as imagens do webtop |
| [x webtop image pull](#x-webtop-image-pull) | Descarregar a imagem do webtop |
| [x webtop image rm](#x-webtop-image-rm) | Remover a imagem do webtop |
| [x webtop image refit](#x-webtop-image-refit) | A imagem do webtop precisou de ajustes, como instalar tipos de letra específicos |


### x webtop image ls

Listar as imagens do webtop


- **Utilização**:

```sh
x webtop image|img ls
```

### x webtop image pull

Descarregar a imagem do webtop


- **Exemplos**:

Descarregar a imagem do Ubuntu KDE para o webtop

```sh
x webtop image pull ubuntu-kde
```

- **Utilização**:

```sh
x webtop image|img pull <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem do webtop |


### x webtop image rm

Remover a imagem do webtop


- **Exemplos**:

Eliminar a imagem ubuntu-kde do webtop

```sh
x webtop image rm ubuntu-kde
```

- **Utilização**:

```sh
x webtop image|img rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem do webtop |


### x webtop image refit

A imagem do webtop precisou de ajustes, como instalar tipos de letra específicos


- **Exemplos**:

O script agent.sh foi usado para refinar a imagem ubuntu-kde e a imagem resultante foi etiquetada com o sufixo "agent" para a identificar

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Utilização**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | imagem do webtop |
| `#2` | Identificadores personalizados |
