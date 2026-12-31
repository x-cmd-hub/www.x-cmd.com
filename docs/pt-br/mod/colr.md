---
url: /pt-br/mod/colr.md
---
# x colr

O Localizador de cores é uma ferramenta para localizar cores ANSI e seus códigos de cor correspondentes. Suporta sistemas de cores de 256 cores e RGB.

## Exemplo

Lista o código de todas as cores da paleta de 256 cores e suas cores aproximadas correspondentes

```sh
x colr
```

Uma tabela com códigos de cor exibindo as 8 cores

```sh
x colr 8
```

Encontra cores semelhantes ao verde

```sh
x colr ls green
```

Exibe as cores aproximadas para o vermelho

```sh
x colr --red
```

Encontra cores semelhantes a rgb(0,128,0)

```sh
x colr 0,128,0
```

Encontra cores semelhantes a #008000

```sh
x colr #008000
```

Exibe cores arco-íris, com valor mínimo de cor RGB de 100, valor máximo de cor RGB de 200 e intervalo de gamut de cor de 50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x colr 8](/pt-br/mod/colr/8.md) | Uma tabela com códigos de cor exibindo as 8 cores |
| [x colr 256](/pt-br/mod/colr/256.md) | Uma tabela de códigos de cor exibindo 256 cores |
| [x colr fz](/pt-br/mod/colr/fz.md) | Lista o código de todas as cores da paleta de 256 cores e suas cores aproximadas correspondentes |
| [x colr ls](/pt-br/mod/colr/ls.md) | Encontra cores semelhantes à cor de 8 cores ou 256 cores especificada |
| [x colr rgb](/pt-br/mod/colr/rgb.md) | Encontra cores semelhantes à cor RGB especificada |
| [x colr rainbow](/pt-br/mod/colr/rainbow.md) | Conteúdo de saída exibido em cores arco-íris |
