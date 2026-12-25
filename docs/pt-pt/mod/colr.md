---
url: /pt-pt/mod/colr.md
---
# x colr

O Localizador de cores é uma ferramenta para localizar cores ANSI e os respetivos códigos de cor. Tem suporte a sistemas de 256 cores e RGB.

## Exemplos

Lista o código de todas as cores da paleta de 256 cores e as respetivas cores aproximadas

```sh
x colr
```

Uma tabela com códigos de cor que apresenta as 8 cores

```sh
x colr 8
```

Encontra cores semelhantes ao verde

```sh
x colr ls green
```

Apresenta as cores aproximadas do vermelho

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

Apresenta cores arco-íris, com valor mínimo de cor RGB de 100, valor máximo de cor RGB de 200 e intervalo de gama de cores de 50

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x colr 8](/pt-pt/mod/colr/8.md) | Uma tabela com códigos de cor que apresenta as 8 cores |
| [x colr 256](/pt-pt/mod/colr/256.md) | Uma tabela de códigos de cor que apresenta 256 cores |
| [x colr fz](/pt-pt/mod/colr/fz.md) | Lista o código de todas as cores da paleta de 256 cores e as respetivas cores aproximadas |
| [x colr ls](/pt-pt/mod/colr/ls.md) | Encontra cores semelhantes à cor de 8 cores ou 256 cores especificada |
| [x colr rgb](/pt-pt/mod/colr/rgb.md) | Encontra cores semelhantes à cor RGB especificada |
| [x colr rainbow](/pt-pt/mod/colr/rainbow.md) | Conteúdo de saída apresentado em cores arco-íris |
