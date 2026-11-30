---
url: /es/mod/webtop/image.md
---
# x webtop image

Gestión de la imagen webtop

## Ejemplos

Listar todas las imágenes locales de webtop

```sh
x webtop img ls
```

Descargar la imagen de Ubuntu KDE para webtop

```sh
x webtop img pull ubuntu-kde
```

Eliminar la imagen ubuntu-kde de webtop

```sh
x webtop img rm ubuntu-kde
```

Este script se utiliza para refinar la imagen ubuntu-kde. La imagen refinada se identificará con el sufijo «custom».

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | Listar las imágenes de webtop |
| [x webtop image pull](#x-webtop-image-pull) | Descargar la imagen de webtop |
| [x webtop image rm](#x-webtop-image-rm) | Eliminar la imagen de webtop |
| [x webtop image refit](#x-webtop-image-refit) | La imagen de webtop necesitó ajustes, como instalar fuentes específicas |


### x webtop image ls

Listar las imágenes de webtop


- **Uso**:

```sh
x webtop image|img ls
```

### x webtop image pull

Descargar la imagen de webtop


- **Ejemplos**:

Descargar la imagen de Ubuntu KDE para webtop

```sh
x webtop image pull ubuntu-kde
```

- **Uso**:

```sh
x webtop image|img pull <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | imagen de webtop |


### x webtop image rm

Eliminar la imagen de webtop


- **Ejemplos**:

Eliminar la imagen ubuntu-kde para webtop

```sh
x webtop image rm ubuntu-kde
```

- **Uso**:

```sh
x webtop image|img rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | imagen de webtop |


### x webtop image refit

La imagen de webtop necesitó ajustes, como instalar fuentes específicas


- **Ejemplos**:

Se usó el script agent.sh para refinar la imagen ubuntu-kde y la imagen resultante se etiquetó con el sufijo "agent" para identificarla

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Uso**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | imagen de webtop |
| `#2` | Identificadores personalizados |
