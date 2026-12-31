---
url: /pt-br/mod/gm.md
---
# x gm

GraphicsMagick é uma poderosa ferramenta de processamento de imagens, semelhante ao ImageMagick.

Este módulo foi projetado principalmente para ajudar os usuários a instalar e usar rapidamente o graphicsmagick por meio do pixi em um ambiente sem graphicsmagick.

Para informações sobre o pixi, acesse https://prefix.dev/ ou execute 'x pixi --help'.

## Exemplo

Converter uma imagem jpg para o formato png

```sh
x gm convert test.jpg test.png
```

Redimensionar uma imagem com uma nova largura

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

Ver os formatos suportados por convert para imagens

```sh
x gm convert -list formats
```

Equivalente ao comando `gm -help`

```sh
x gm -- -help
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gm --](/pt-br/mod/gm/--.md) | Executar diretamente o comando 'gm' |
