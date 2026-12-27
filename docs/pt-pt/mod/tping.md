---
url: /pt-pt/mod/tping.md
---
# x tping

Este módulo aproveita o protocolo TCP e usa o curl para estabelecer uma conexão TCP simples em texto claro, da sua máquina local para o host e a porta de destino.


::: tip Para resolver o problema em que versões do curl anteriores à v8.4 e o curl.exe no Windows exigem a desconexão manual da conexão TCP ao obter dados do host de destino,
use 'x cosmo curl' para invocar o binário curl do cosmo.

Para informações sobre o cosmo, use 'x cosmo -h'
:::


## Exemplos

Exibe os resultados do ping no modo padrão (modo detalhado, porta 80)

```sh
x tping bing.com
```

Exibe os resultados do ping como um mapa de calor

```sh
x tping --heatmap bing.com
```

Exibe os resultados do ping em modo de gráfico de barras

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
| [x tping run](/pt-pt/mod/tping/run.md) | Envia uma conexão TCP |
