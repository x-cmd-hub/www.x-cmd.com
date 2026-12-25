---
url: /pt-pt/mod/ping/cookbook-1.md
---

# x ping - Dê vida aos teus testes de ping!

O comando `ping` é a canivete suíça do diagnóstico de rede — quase toda a gente que trabalha com computadores já o usou. Mas tu já sentiste que a saída de texto dele, que não muda há décadas, é um pouco monótona e não intuitiva o suficiente? O `x ping` vai injetar nova vitalidade nos teus testes de `ping`, dando-te um retrato claro das condições de rede por meios coloridos e visuais.

Imagina passar de uma TV preto-e-branco para o ecrã ultra-HD colorida — é esse salto de experiência que o `x ping` entrega!

## Golpe básico: uma experiência de ping mais inteligente

O uso mais básico é tão simples quanto o teu `ping` de sempre. O `x ping` seleciona de forma inteligente um alvo padrão (se nenhum for informado), ou tu podes especificar explicitamente o host de destino.

```sh
x ping bing.com
```

![ping_1](/pt-pt/data-image/mod/ping_1.webp)

Quando tu executas esse comando, o `x ping` inicia e exibe os resultados num "modo verbose" melhorado. Tu verás cada resposta do ping marcada com cores, com o tempo de resposta, o TTL, a contagem de bytes e outras informações claramente organizadas — muito mais fácil de ler e analisar do que o `ping` nativo.

## Visualização de dados: os resultados do ping de relance

A verdadeira força do `x ping` está nos seus diversos modos de visualização. Vamos ver os dois mais populares: mapa de calor e gráfico de barras.

::::ul
:::li Modo mapa de calor (`--heatmap`): uma visão das tendências de jitter da rede
Se tu queres entender rapidamente a estabilidade da tua ligação de rede ao longo do tempo, o modo mapa de calor é a melhor escolha.

```sh
x ping --heatmap x-cmd.com
```

![ping_m](/pt-pt/data-image/mod/ping_m.webp)

Este comando exibe o resultado de `ping x-cmd.com` em forma de mapa de calor. Cada quadradinho representa um `ping`, com as cores representando os tempos de resposta: em geral o verde indica latência baixa, enquanto amarelo, laranja e vermelho indicam latências progressivamente maiores, e timeouts ou erros aparecem de forma destacada (como em cores escuras ou marcadores especiais).

Pelo mapa de calor, tu não só ves cada ponto de dados, como também capta tendências macro de jitter na rede, problemas periódicos ou mudanças na qualidade da rede em períodos específicos.
:::

:::li Modo gráfico de barras (`--bar`): sinta as oscilações de latência de forma intuitiva
O modo gráfico de barras desenha um bloco de barra colorido para o tempo de resposta de cada ping.

```sh
x ping --bar bing.com
```

![ping_b](/pt-pt/data-image/mod/ping_b.webp)

Nesse modo, o tempo de resposta de cada pacote de ping vira um bloco de cor vivo, normalmente blocos de caracteres empilhados verticalmente (como `▂▃▅▆▇█`). As cores também mudam conforme os níveis de latência. Essa abordagem permite que tu vejas de forma muito intuitiva a latência de cada ping, identificando rapidamente picos repentinos ou latência alta constante.
:::
::::

## Abrace os padrões: a mágica do subcomando `vis`

Uma das filosofias de design do `x ping` é a boa integração com as ferramentas existentes. Se tu estás habituado a usar o comando `ping` nativo do sistema, ou tens parâmetros nativos específicos do `ping` que precisa de usar, o `x ping` ainda pode servir-te!

Pelo subcomando `vis` (visualize), tu podes encaminhar a saída dos comandos `ping` nativos para o `x ping vis` e processá-la para visualização.

```sh
ping bing.com | x ping vis --heatmap
```

Este comando primeiro executa o `ping bing.com` nativo do sistema e depois passa a saída predefinida dele em tempo real para o `x ping vis`. Ao receber esses dados brutos, o `x ping vis` os analisa e exibe em forma de mapa de calor.

Isso significa que tu podes continuar a usar tranquilamente os parâmetros do comando `ping` nativo que já conhece (por exemplo, `ping -c 10 -i 0.2 bing.com`), depois encaminhar o resultado para o `x ping vis` e especificar qualquer modo de visualização que quiser (como `--bar`, `--verbose` etc.).

## Explorar mais

Além dos recursos principais mencionados acima, o `x ping` oferece outras opções práticas, como:

::::ul
:::li `-c <count>`
Especifica o número de requisições de ping a enviar.
:::

:::li `-w <seconds>`
Especifica o tempo limite de espera por respostas (em sistemas diferentes, os parâmetros de timeout do ping nativo podem variar, e o `x ping` tenta se adaptar).
:::

:::li `--raw`
Emite os dados em forma bruta para processamento posterior em scripts.
:::

:::li `--csv` / `--tsv`
Emite no formato CSV ou TSV para facilitar a importação em folhas de cálculo ou outras ferramentas de análise de dados.
:::
::::

::: tip
O `x ping` não é apenas um simples wrapper do comando `ping` — é um assistente de diagnóstico de rede poderoso que te ajuda a entender as condições da rede de forma mais rápida e precisa de por meio de visualizações intuitivas.
:::

Experimenta o `x ping` agora e vivencie um diagnóstico de rede pela linha de comandos mais inteligente e eficiente!
