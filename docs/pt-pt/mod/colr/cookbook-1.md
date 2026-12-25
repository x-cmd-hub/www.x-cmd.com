---
url: /pt-pt/mod/colr/cookbook-1.md
---


# x colr: o teu assistente de cores no terminal

O `x colr` é uma ferramenta de linha de comandos poderosa para encontrar e usar cores no terminal com facilidade. Ele tem suporte a vários sistemas de cor, incluindo 8 cores, 256 cores e RGB, e traz recursos que te ajudam a encontrar as cores certas e exibi-las de maneiras diferentes.

## Início rápido

Usar o `x colr` é muito simples. O uso mais básico é executar `x colr` direto, o que lista todas as cores da paleta de 256 cores com os seus códigos e as cores aproximadas.

```bash
x colr
```

Queres ver a paleta de 8 cores? É só executar:

```bash
x colr 8
```

## Encontrar cores semelhantes

A força do `x colr` está em conseguir achar cores semelhantes a partir dos nomes ou códigos que tu informas. Por exemplo, para achar cores parecidas com o verde:

```bash
x colr ls green
```

Tu também podes usar códigos de cor RGB:

```bash
x colr rgb(0, 128, 0)  # Ou usa o hex #008000
```

Ou digita direto os códigos hexadecimais de cor:

```bash
x colr #008000
```


## Uso avançado: efeitos arco-íris e faixas personalizadas

O `x colr` também gera saídas em arco-íris e permite personalizar as faixas de cor e os passos:

```bash
x colr rainbow --min 100 --max 200 --step 50
```

Isso gera uma saída em arco-íris com valor RGB mínimo 100, valor RGB máximo 200 e passo de tamanho 50. Tu ajustas os parâmetros `--min`, `--max` e `--step` conforme precisar. O parâmetro `--color` indica se o uso é em true color ou em 256 cores. O parâmetro `--norand` desliga a geração de cores aleatórias.


## Esquemas de cor prontos

O `x colr` oferece alguns esquemas de cor prontos, como:

::::ul
::: li **`--blue`**: exibe as cores aproximadas de azul, ciano e turquesa
:::
::: li **`--pink`**: exibe as cores aproximadas de roxo, rosa e magenta
:::
::: li **`--purple`**: exibe as cores aproximadas de azul, roxo e magenta
:::
::: li **`--red`**: exibe as cores aproximadas de vermelho, marrom-escuro e rosa
:::
::: li **`--yellow`**: exibe as cores aproximadas de amarelo e laranja
:::
::: li **`--green`**: exibe as cores aproximadas de verde, verde-azulado, oliva e lima
:::
::: li **`--gray`**: exibe as cores aproximadas de cinza
:::
::: li **`--black`**: exibe as cores aproximadas de cinza e preto
:::
::: li **`--white`**: exibe as cores aproximadas de cinza e branco
:::
::::


Por exemplo, para ver as cores aproximadas do vermelho:

```bash
x colr --red
```


## Resumo

O `x colr` é uma ferramenta de cores poderosa que facilita o trabalho com cores no terminal. Seja para encontrar cores semelhantes, gerar efeitos de arco-íris ou usar esquemas prontos, o `x colr` atende ao que tu precisas e deixa o teu terminal mais colorido. Experimenta: ele é muito útil em shell scripts e em aplicações de terminal.
