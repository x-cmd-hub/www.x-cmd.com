---
url: /pt-pt/mod/bwh/iso.md
---
# x bwh iso

Gere as imagens ISO do teu VPS.

## Exemplos

Mostrar e fornecer as informações da imagem instalada.

```sh
x bwh iso
```

Mostrar as informações da imagem atualmente instalada

```sh
x bwh iso current
```

Definir ubuntu-20.04-x86_64 como imagem ISO de arranque

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | Mostrar as informações atuais do mirror |
| [x bwh iso ls](#x-bwh-iso-ls) | Mostrar a lista de sistemas operativos disponíveis |
| [x bwh iso unmount](#x-bwh-iso-unmount) | Remove a imagem ISO e configura a VM para arrancar a partir do armazenamento principal. |
| [x bwh iso mount](#x-bwh-iso-mount) | Define a imagem ISO a partir da qual arrancar. |


### x bwh iso current

Mostrar as informações atuais do mirror


- **Utilização**:

```sh
x bwh iso current
```

### x bwh iso ls

Mostrar a lista de sistemas operativos disponíveis


- **Utilização**:

```sh
x bwh iso ls
```

### x bwh iso unmount

Remove a imagem ISO e configura a VM para arrancar a partir do armazenamento principal.


- **Utilização**:

```sh
x bwh iso unmount
```

### x bwh iso mount

Define a imagem ISO a partir da qual arrancar.


- **Utilização**:

```sh
x bwh iso mount
```