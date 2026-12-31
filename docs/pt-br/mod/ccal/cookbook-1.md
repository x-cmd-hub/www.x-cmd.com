---
url: /pt-br/mod/ccal/cookbook-1.md
---

# x ccal - Seu assistente de calendário lunar no terminal

Para os usuários chineses, o calendário lunar, os termos solares, os festivais tradicionais e os indicadores de bom e mau agouro do almanaque são referências importantes para a vida diária e para o planejamento dos festivais. No entanto, o comando `cal` padrão do Unix/Linux oferece apenas uma visão concisa do calendário gregoriano, sem dar conta das informações da cultura tradicional.
O `x ccal` foi criado com esse propósito. É uma ferramenta de calendário de terminal desenhada para usuários chineses, dedicada a fornecer informações completas de calendário lunar e de almanaque na sua linha de comando.

Com o `x ccal`, você vê rapidamente datas lunares, termos solares, festivais tradicionais, calendários de feriados e até informações de bom e mau agouro do almanaque no terminal, sem precisar de páginas web ou aplicativos de celular. Ele reúne interfaces interativas poderosas, busca difusa e troca entre múltiplas visões, oferecendo um suporte a calendário lunar elegante e prático para quem vive no terminal.

## Início rápido: visão geral do calendário interativo

O uso mais comum e intuitivo do `x ccal` é rodar o comando diretamente. Ele exibe o calendário gregoriano e lunar do mês atual no modo interativo.

```sh
# Equivalente a x ccal fz
x ccal
```

![ccal_fz](/pt-br/image/mod/ccal.1_1.webp)

Quando você executa `x ccal`, ele entra por padrão na interface de calendário interativo baseada no `fzf` (equivalente a rodar `x ccal fz`).
Essa interface mostra claramente as datas gregorianas do mês atual, com as datas lunares correspondentes, os dias da semana, os festivais e os itens de "propício" e "a evitar" do almanaque marcados ao lado, deixando as informações lunares claras de relance.

::: tip Visão geral dos recursos interativos
O `x ccal` tem vários recursos interativos práticos:
:::

::::ul
:::li **Navegação entre páginas**: use `Ctrl-p` para ir ao mês anterior e `Ctrl-n` para ir ao próximo mês.
:::
:::li **Busca difusa**: digite datas gregorianas (por exemplo, `2023-10-01`), nomes de festivais (por exemplo, `Mid-Autumn Festival`, `Qingming`) ou até palavras-chave aproximadas. O `fzf` localiza tudo isso rapidamente, o que melhora muito a eficiência da busca.
:::
:::li **Troca de visão**: além da visão de dia padrão, o x-cmd também oferece **visão de mês** e **visão de ano**. Você pode alternar entre as visões usando TAB e ENTER.
:::
::::

### Visão mensal dos termos solares e dos feriados (visão de mês)

Na visão de mês, você vê de relance os 24 termos solares, as datas dos feriados e os dias de trabalho remanejados de cada mês.
Além de trocar por `TAB` na visão de dia, você também pode abrir direto a interface interativa da visão de mês pelo subcomando `fzm`.

```sh
x ccal fzm
```

![ccal_fzm](/pt-br/image/mod/ccal.1_2.webp)

### Visão anual dos festivais e do zodíaco (visão de ano)

Se você quer ver as datas dos festivais tradicionais de um determinado ano, o signo do zodíaco daquele ano e se há um mês intercalado, a visão de ano é a melhor escolha.
Da mesma forma, além de trocar por `TAB` nas outras visões, você também pode abrir direto a interface interativa da visão de ano pelo subcomando `fzy`.

```sh
x ccal fzy
```

![ccal_fzy](/pt-br/image/mod/ccal.1_3.webp)

## Consultar informações detalhadas de datas específicas

A interface interativa é boa para navegar e buscar, mas se você só precisa pegar rapidamente as informações detalhadas de "almanaque" de um dia específico — data lunar, calendário de ramos e galhos, estrela de valor, indicadores de bom e mau agouro etc. — o subcomando `info` é uma escolha mais direta.

### Ver os detalhes de hoje

Se quiser saber as informações detalhadas de hoje, basta rodar o subcomando `info` sem nenhum parâmetro:

```sh
x ccal info
```

![ccal_i](/pt-br/image/mod/ccal.1_4.webp)

Este comando exibe as informações detalhadas de "almanaque" da data atual. Você vê a data gregoriana, a data lunar, o ano/mês/dia no ciclo de ramos e galhos, a estrela de valor do dia e, o mais importante, os itens de "propício" e "a evitar" do almanaque. Essas informações são valiosas para quem segue os costumes tradicionais.

### Ver uma data específica

O subcomando `info` também permite consultar datas específicas futuras ou passadas.

```sh
x ccal info 2025-6-20
```

![ccal_info](/pt-br/image/mod/ccal.1_5.webp)

Basta acrescentar a data que você quer consultar depois do `info` (formato: `YYYY`,`YYYY-MM`,`YYYY-MM-DD`) e o `x ccal` apresenta as informações detalhadas do calendário desse dia.

## Personalização: ajuste o seu `x ccal`

O `x ccal` oferece algumas opções de configuração que permitem ajustar a exibição conforme suas preferências pessoais. Use a opção `--cfg` para ver ou modificar essas configurações.

### Mudar a nomenclatura dos dias da semana (`--cfg wdtitle`)

Algumas pessoas chamam os dias da semana de "segunda-feira" (zhōuyī), "terça-feira" (zhōuèr), enquanto outras preferem "lǐbàiyī", "lǐbàièr". O `x ccal` permite trocar facilmente entre eles pela opção `--cfg`.

```sh
x ccal --cfg wdtitle=libai
```

![ccal_cfg](/pt-br/image/mod/ccal.1_6.webp)

Este comando muda a exibição dos dias da semana no calendário do padrão "zhōu" para "lǐbài". Você pode ver todas as opções configuráveis e seus valores atuais com `x ccal --cfg`.

## Mais informações

Visite nossa página inicial para mais informações: https://x-cmd.com/mod/ccal
