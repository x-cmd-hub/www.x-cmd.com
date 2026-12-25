---
url: /pt-pt/mod/font/cookbook-1.md
---

# `x font` -- instalação de fontes e embelezamento do terminal

Recebemos com frequência perguntas nos comentários sobre por que o terminal mostra texto quebrado e como ter símbolos do Powerline ou os vários ícones de programação. Se tu também tens esse problema, o módulo `x font` foi feito para ti.

O módulo `x font` foi projetado para oferecer um jeito rápido e prático de instalar as [Nerd Fonts](https://www.nerdfonts.com/) e as [Noto Fonts](https://fonts.google.com/noto). Este módulo resolve principalmente os seguintes problemas centrais:

::::ul
:::li Instalação automatizada
Ajuda o utilizador a identificar e usar automaticamente `brew`, `apt` ou métodos de download direto para instalar fontes globalmente, conforme o cenário
:::

:::li Otimização para a região da China
Para os utilizadores da China, otimizamos os métodos de instalação e as fontes de download para evitar possíveis problemas de rede, garantindo que as fontes sejam descarregadas e instaladas sem falhas
:::

:::li Embelezar o terminal
Ao instalar Nerd Fonts que contêm uma grande quantidade de glifos de ícones, o teu terminal, software TUI (como Neovim, tmux, lazygit etc.) e vários prompts (como Oh My Posh, Starship) passam a exibir corretamente os ícones e símbolos, despedindo-se dos "blocos de tofu" e do texto quebrado
:::
::::

## Diz adeus ao texto quebrado, abrace um terminal bonito

Nos ambientes de desenvolvimento modernos, um terminal bonito e poderoso é chave para melhorar a eficiência e o humor. Muitas ferramentas, plugins e temas populares de terminal (como Oh My Posh, Starship, plugins do Neovim, Powerline etc.) dependem de fontes específicas para exibir vários ícones, símbolos e ligatures. Se a fonte do teu terminal não estiver configurada corretamente, tu podes ver:

::::ul
:::li Texto quebrado ou "blocos de tofu"
Impossibilidade de exibir caracteres específicos, que aparecem como quadrados ou pontos de interrogação
:::

:::li Ícones faltando
Os ícones bonitos dos prompts ou das ferramentas não aparecem
:::

:::li Tipografia ruim
As ligatures de código não têm efeito, afetando a experiência de leitura do código
:::
::::

O `x font` nasceu para resolver esses problemas.

## O que são as Nerd Fonts?

![nerd-fonts](/pt-pt/image/mod/font.1_1.webp)

As [Nerd Fonts](https://www.nerdfonts.com/) são um projeto que une fontes de programação populares (como Fira Code, JetBrains Mono, Hack, Cascadia Code etc.) com uma grande quantidade de glifos de ícones. Esses glifos vêm de várias bibliotecas de ícones populares, incluindo:

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Símbolos do Powerline**
- **Material Design Icons**
- ...e mais!

Ao instalar as Nerd Fonts, o teu terminal passa a exibir esses ícones ricos, deixando a tua interface de linha de comandos mais intuitiva e bonita.

## O que são as Noto Fonts?

As [Noto Fonts](https://fonts.google.com/noto) são uma família de fontes desenvolvida pelo Google, para suportar todos os idiomas do mundo e eliminar os "blocos de tofu" (os quadrados que aparecem quando a fonte não tem suporte a certos caracteres). Entra elas, a fonte **Noto Color Emoji** é essencial para exibir corretamente emojis em cores no terminal, especialmente ao lidar com texto contendo chinês, japonês, coreano e outros caracteres.

## Detalhes do comando `x font`

O módulo `x font` quer simplificar o processo de instalação de fontes, deixando-te sem se preocupar se o método por baixo é `brew` ou `apt`, e sem descarregar e extrair na mão.

### TLDR (Início rápido)

Habilita a TUI interativa do `fzf` para selecionar e descarregar as fontes

```sh
x font i
```

Considerando o uso do terminal e os ícones e ligatures necessários para embelezar os softwares TUI mais comuns, recomendamos a **Fira Code Nerd Font**.

```sh
x font install nerd/FiraCode
# Ou
x font nerd installl FiraCode
```

### Subcomandos principais

::::ul
:::li Instalar fonte (`install` / `i`)
Este é o comando mais usado do `x font`, serve para instalar a Nerd Font especificada.
```bash
x font install nerd/<font_name>
# Exemplos:
x font i nerd/FiraCode         # Instalar a Fira Code Nerd Font (recomendada)
x font i nerd/CascadiaCode     # Instalar a CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # Instalar a JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # Instalar a Cascadia Code Nerd Font
```
O `x font` deteta automaticamente o teu sistema operativo, escolhe a fonte de download, instala no diretório do sistema correspondente e usa `fc-cache` para renovar a cache do diretório de fontes
:::

:::li Listar as Nerd Fonts (`nerd ls`)
Se tu não tens certeza de quais Nerd Fonts estão disponíveis para instalação, usa este comando para ver a lista compatíveis.
```bash
x font nerd
## Ou
x font nerd ls
```
Executar este comando lista todas as Nerd Fonts e habilita a TUI interativa do `fzf` para pré-visualizar as informações das fontes e selecionar as fontes para descarregar
:::

:::li Obter ajuda (`-h` / `--help`)
Quando esquecer os comandos ou quiser ver mais opções, tu sempre podes usar o comando de ajuda.
```bash
x font -h
```
:::
::::

::: warning
Depois de instalar as fontes no sistema, tu também precisas aplicar a fonte nos terminais e editores específicos. Editores diferentes têm métodos de configuração diferentes.
:::

## Observação

Depois de instalar as fontes no sistema, <u>tu também precisas aplicar a fonte nos terminais e editores específicos</u>. Editores diferentes têm métodos de configuração diferentes. Reunimos alguns métodos, vê o [próximo capítulo](/pt-pt/mod/font/cookbook-2.md).

## Perguntas frequentes e solução de problemas

::::ul
:::li Texto quebrado ou "blocos de tofu"
**Causa:** o motivo mais comum é o emulador de terminal não estar configurado para usar as Nerd Fonts, ou a fonte instalada não ser uma versão Nerd Fonts.
**Solução:** garante que tu instalaste as Nerd Fonts via `x font` e configurou corretamente o teu emulador de terminal conforme os passos acima, selecionando um nome de fonte terminado em "Nerd Fonts".
:::

:::li Ícones não aparecem
**Causa:** o mesmo de acima — o terminal não está configurado para usar as Nerd Fonts, ou a ferramenta que tu usas (como o Oh My Posh) tem um conjunto de ícones configurado que não bate inteiramente com a tua Nerd Font instalada.
**Solução:** confirma se a configuração de fonte do terminal está correta. Se o problema persistir, verifica a configuração da tua ferramenta para garantir que o conjunto de ícones usado esteja incluído na tua Nerd Font.
:::

:::li Problemas de rede causando falhas no download
**Causa:** embora o `x font` tenha sido otimizado para as redes da região da China, ainda podem ocorrer oscilações de rede ocasionais.
**Solução:** tenta executar o comando `x font install` de novo. Se o problema persistir, verifica a tua ligação de rede ou tenta descarregar manualmente os ficheiros de fonte pelo [site oficial das Nerd Fonts](https://www.nerdfonts.com/font-downloads) e instalá-los.
:::
::::

## Fontes recomendadas

::::ul
:::li Fira Code Nerd Font
**Motivo da recomendação:** legibilidade excelente, recursos de ligatures lindos (como o `->` virando uma seta), muito apoio e adoção da comunidade. É a fonte de programação preferida de muitos desenvolvedores.
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**Motivo da recomendação:** a [Cascadia Code](https://github.com/microsoft/cascadia-code) é uma fonte de programação monoespaçada criada pela Microsoft especificamente para desenvolvedores, e também é a fonte predefinida do Windows Terminal, com legibilidade e estética excelentes. A Caskaydia Cove é o reempacotamento feito pelo projeto Nerd Fonts, que acrescenta ainda uma grande quantidade de símbolos e ícones de programação.
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**Motivo da recomendação:** desenhada especificamente para desenvolvedores, com formas de glifo exclusivas e legibilidade excelente, também com suporte a ligatures — outra escolha muito popular.
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**Motivo da recomendação:** garante que o teu terminal exibe corretamente emojis em cores, evitando emojis em preto e branco ou ausentes.
`x font nerd install Noto`
:::
::::

## Resumo

O módulo `x font` simplifica muito o processo de instalação das Nerd Fonts e das Noto Fonts, resolvendo em especial o ponto de dor do download de rede para os utilizadores da China. Com comandos simples, tu injetas uma vitalidade nova no teu terminal, despede-se do texto quebrado e dos ícones que faltam e aproveita um ambiente de desenvolvimento de verdade bonito e eficiente.

De agora em diante, deixa o teu terminal agradável também aos olhos!
