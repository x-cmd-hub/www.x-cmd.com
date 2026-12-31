---
url: /pt-br/mod/bwh/iso.md
---
# x bwh iso

Gerencie as imagens ISO da sua VPS.

## Exemplo

Exibir e fornecer as informações da imagem instalada.

```sh
x bwh iso
```

Exibir as informações da imagem atualmente instalada

```sh
x bwh iso current
```

Definir a imagem ISO de inicialização como ubuntu-20.04-x86_64

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | Exibir as informações atuais do espelho |
| [x bwh iso ls](#x-bwh-iso-ls) | Exibir a lista de sistemas operacionais disponíveis |
| [x bwh iso unmount](#x-bwh-iso-unmount) | Remove a imagem ISO e configura a VM para inicializar a partir do armazenamento principal. |
| [x bwh iso mount](#x-bwh-iso-mount) | Define a imagem ISO a partir da qual inicializar. |


### x bwh iso current

Exibir as informações atuais do espelho


- **Uso**:

```sh
x bwh iso current
```

### x bwh iso ls

Exibir a lista de sistemas operacionais disponíveis


- **Uso**:

```sh
x bwh iso ls
```

### x bwh iso unmount

Remove a imagem ISO e configura a VM para inicializar a partir do armazenamento principal.


- **Uso**:

```sh
x bwh iso unmount
```

### x bwh iso mount

Define a imagem ISO a partir da qual inicializar.


- **Uso**:

```sh
x bwh iso mount
```