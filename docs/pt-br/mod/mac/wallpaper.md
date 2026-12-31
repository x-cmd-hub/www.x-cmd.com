---
url: /pt-br/mod/mac/wallpaper.md
---
# x mac wallpaper

Gerenciamento do papel de parede da área de trabalho

## Exemplo

Ver o papel de parede usado na Área de Trabalho 1

```sh
x mac wallpaper info 1
```

Substituir o papel de parede da área de trabalho atual pela imagem localizada em "$HOME/xcmd.png"

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | Obter o caminho do papel de parede de uma área de trabalho especificada (padrão: 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | Definir o papel de parede da área de trabalho com uma imagem de um caminho de arquivo especificado (deve ser definido fora do modo de tela cheia) |


### x mac wallpaper info

Obter o caminho do papel de parede de uma área de trabalho especificada (padrão: 1)


- **Uso**:

```sh
x mac wallpaper info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número da área de trabalho |


### x mac wallpaper set

Definir o papel de parede da área de trabalho com uma imagem de um caminho de arquivo especificado (deve ser definido fora do modo de tela cheia)


- **Uso**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da imagem |
| `#2` | Número da área de trabalho (por padrão, a área de trabalho atual) |
