---
url: /pt-pt/mod/gm.md
---
# x gm

GraphicsMagick é uma poderosa ferramenta de processamento de imagens, semelhante ao ImageMagick.

Este módulo foi concebido principalmente para ajudar os utilizadores a instalar e usar rapidamente o graphicsmagick através do pixi num ambiente sem graphicsmagick.

Para informações sobre o pixi, acede a https://prefix.dev/ ou executa 'x pixi --help'.

## Exemplos

Converter uma imagem jpg para o formato png

```sh
x gm convert test.jpg test.png
```

Redimensionar uma imagem para uma nova largura

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

Ver os formatos de imagem suportados por convert

```sh
x gm convert -list formats
```

Equivalente ao comando `gm -help`

```sh
x gm -- -help
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gm --](/pt-pt/mod/gm/--.md) | Executar diretamente o comando 'gm' |
