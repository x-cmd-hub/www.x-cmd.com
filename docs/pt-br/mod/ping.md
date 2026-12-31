---
url: /pt-br/mod/ping.md
---
# x ping

Ferramenta de teste de conectividade de rede ping para verificar se um host está acessível.

Suporta vários modos de saída visual como mapa de calor, gráfico de barras, etc.

## Exemplo

Exemplo: executa ping para bing.com por padrão

```sh
x ping
```

Exemplo: executa ping para bing.com

```sh
x ping bing.com
```

Exemplo: envia 4 pacotes ping para 8.8.8.8

```sh
x ping -c 4 8.8.8.8
```

Exemplo: exibe os resultados do ping como mapa de calor

```sh
x ping --heatmap 8.8.8.8
```

Exemplo: exibe os resultados do ping como gráfico de barras

```sh
x ping --bar bing.com
```

Exemplo: processa a saída do ping e exibe como mapa de calor

```sh
ping bing.com | x ping vis --heatmap
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x ping --run](/pt-br/mod/ping/--run.md) | Executa o comando ping e exibe os resultados graficamente |
| [x ping vis](/pt-br/mod/ping/vis.md) | Visualizar os resultados do comando ping informado |
| [x ping --](/pt-br/mod/ping/--.md) | Executar o comando ping diretamente |
