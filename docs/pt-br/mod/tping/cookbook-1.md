---
url: /pt-br/mod/tping/cookbook-1.md
---

# x tping - Teste de ping de porta TCP com saída visual, sem necessidade de instalação

O comando `ping` usa o protocolo ICMP e não consegue testar portas TCP diretamente. É aí que entra o `x tping`.

O `x tping` oferece uma solução simples para testar a conectividade e a latência de portas TCP em hosts remotos, com três modos de visualização: mapa de calor, gráfico de barras e visão detalhada.

## Saída no modo mapa de calor

Este modo gera um mapa de calor a partir do tempo de latência. Cores mais claras indicam latência menor, enquanto cores mais escuras indicam latência maior (XXX indica requisições pendentes).

Rode o comando abaixo para testar rapidamente a conectividade com a porta 80 de `bing.com` e exibir o resultado como um mapa de calor:

```sh
x tping -m bing.com
```

![x tping -m](/pt-br/image/mod/tping.1_m.webp)

::: tip
Além do mapa de calor, a saída inclui o endereço IP do host de destino, o número de tentativas de conexão, o tempo médio de conexão e outras estatísticas
:::

## Saída no modo detalhado

Para dados de lista mais detalhados, use o modo detalhado para exibir os resultados do ping.

```sh
x tping bing.com
```

![x tping](/pt-br/image/mod/tping.1.webp)

Este comando exibe os resultados do ping da porta 80 de `bing.com` em formato de lista.

Além da porta 80 padrão, você pode especificar outra porta adicionando `:` seguido do número da porta depois do host de destino. Por exemplo:

```sh
x tping bing.com:443
```

## Saída no modo gráfico de barras

O modo gráfico de barras usa a altura e a cor da barra para representar o tempo de latência. Latência menor produz barras mais altas e de cor mais clara, enquanto latência maior produz barras mais baixas e mais escuras (X indica requisições pendentes).

```sh
x tping -b bing.com
```

![x tping -b](/pt-br/image/mod/tping.1_b.webp)

::: info
O x tping suporta três modos de saída visual: mapa de calor, gráfico de barras e visão detalhada
:::

---
[Mais] Para saber mais sobre o módulo tping, visite x-cmd.com/mod/tping
