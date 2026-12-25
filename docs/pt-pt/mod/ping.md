---
url: /pt-pt/mod/ping.md
---
# x ping

Ferramenta ping de teste de conectividade de rede para verificar se um anfitrião está acessível.

Tem suporte a vários modos de saída visual, como mapa de calor, gráfico de barras, etc.

## Exemplos

Exemplo: executa ping para bing.com por defeito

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

Exemplo: mostra os resultados do ping como mapa de calor

```sh
x ping --heatmap 8.8.8.8
```

Exemplo: mostra os resultados do ping como gráfico de barras

```sh
x ping --bar bing.com
```

Exemplo: processa a saída do ping e mostra-a como mapa de calor

```sh
ping bing.com | x ping vis --heatmap
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x ping --run](/pt-pt/mod/ping/--run.md) | Executa o comando ping e mostra os resultados graficamente |
| [x ping vis](/pt-pt/mod/ping/vis.md) | Visualizar os resultados do comando ping indicado |
| [x ping --](/pt-pt/mod/ping/--.md) | Executar o comando ping diretamente |
