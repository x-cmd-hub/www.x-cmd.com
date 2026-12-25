---
url: /pt-pt/mod/mac/wallpaper.md
---
# x mac wallpaper

Gestão do papel de parede do ambiente de trabalho

## Exemplos

Ver o papel de parede usado no Ambiente de Trabalho 1

```sh
x mac wallpaper info 1
```

Substituir o papel de parede do ambiente de trabalho atual pela imagem localizada em "$HOME/xcmd.png"

```sh
x mac wallpaper set "$HOME/xcmd.png"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x mac wallpaper info](#x-mac-wallpaper-info) | Obter o caminho do papel de parede de um ambiente de trabalho especificado (predefinição: 1) |
| [x mac wallpaper set](#x-mac-wallpaper-set) | Definir o papel de parede do ambiente de trabalho com uma imagem de um caminho de ficheiro especificado (deve ser definido fora do modo de ecrã inteiro) |


### x mac wallpaper info

Obter o caminho do papel de parede de um ambiente de trabalho especificado (predefinição: 1)


- **Utilização**:

```sh
x mac wallpaper info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do ambiente de trabalho |


### x mac wallpaper set

Definir o papel de parede do ambiente de trabalho com uma imagem de um caminho de ficheiro especificado (deve ser definido fora do modo de ecrã inteiro)


- **Utilização**:

```sh
x mac wallpaper set <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da imagem |
| `#2` | Número do ambiente de trabalho (por defeito, o ambiente de trabalho atual) |
