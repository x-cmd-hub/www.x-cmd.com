---
url: /pt-pt/mod/tping.md
---
# x tping

Este módulo tira partido do protocolo TCP e usa o curl para estabelecer uma ligação TCP simples em texto claro, da tua máquina local para o host e a porta de destino.


::: tip Para resolver o problema de as versões do curl anteriores à v8.4 e o curl.exe no Windows exigirem que se desligue manualmente a ligação TCP ao obter dados do host de destino,
usa 'x cosmo curl' para invocar o binário curl do cosmo.

Para informações sobre o cosmo, usa 'x cosmo -h'
:::


## Exemplos

Apresenta os resultados do ping no modo predefinido (modo detalhado, porta 80)

```sh
x tping bing.com
```

Apresenta os resultados do ping como um mapa de calor

```sh
x tping --heatmap bing.com
```

Apresenta os resultados do ping em modo de gráfico de barras

```sh
x tping --bar bing.com:80
```

Executa 10 pings e para (limita o número de pings)

```sh
x tping -n 10 bing.com
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tping run](/pt-pt/mod/tping/run.md) | Envia uma ligação TCP |
