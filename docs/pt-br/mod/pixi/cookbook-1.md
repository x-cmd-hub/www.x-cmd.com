---
url: /pt-br/mod/pixi/cookbook-1.md
---

# x pixi - Domine facilmente o Pixi, a ferramenta multiplataforma de gerenciamento de pacotes

Para aficionados de linha de comando que buscam eficiência e consistência multiplataforma, o `pixi` é uma excelente ferramenta baseada no poderoso ecossistema conda. O módulo `x pixi` vai além, buscando oferecer a você uma experiência de `pixi` mais suave e inteligente. Ele não só lida automaticamente com a instalação e a ativação do `pixi`, como também otimiza a experiência de download para os usuários na China, introduzindo comandos convenientes como `la`, `use` etc., deixando o gerenciamento de pacotes e a configuração de ambiente mais simples do que nunca.

<Terminal demo="/mod/pixi.en.json" size="large" />

## Primeira vez executando? O `x pixi` resolve tudo para você!

Esqueça as etapas de instalação tediosas! Quando você executa pela primeira vez os comandos relacionados ao `x pixi`, ele detecta o ambiente automaticamente. Se o `pixi` ainda não estiver instalado, o `x pixi` baixa, instala e ativa para você. Para os usuários na China continental, ele também seleciona de forma inteligente a fonte de mirror mais rápida do Codeberg, encerrando a espera pelo download.

::: tip
Se você só quer explorar o mundo do `pixi`, rode o `x pixi` diretamente para iniciar a interface interativa
:::

Se você só quer explorar o mundo do `pixi`, basta rodar:

```sh
x pixi
```

Isso abre uma interface interativa (baseada no `fzf`), que permite que você:

1.  **Faça buscas difusas** pelo enorme número de pacotes suportados pelo `pixi`.
2.  **Pré-visualize** os detalhes dos pacotes em tempo real.
3.  **Escolha rapidamente** os próximos passos, como ver detalhes, rodar temporariamente, instalar globalmente etc.

**(Ilustração: a interface interativa de busca e pré-visualização do fzf aberta pelo `x pixi`)**

Este navegador interativo é um excelente ponto de entrada para descobrir novas ferramentas e conhecer os detalhes dos pacotes.

## Gerenciamento de pacotes: `use` e `unuse`

O `x pixi` traz os comandos `use` e `unuse` no estilo x-cmd, permitindo que você gerencie de forma mais intuitiva os pacotes de software instalados globalmente pelo `pixi` (esses pacotes geralmente ficam no diretório `~/.pixi/bin`).

**Instalar ferramentas:**

Quer instalar o shell `fish` no seu ambiente de usuário? Basta:

```sh
x pixi use fish
```

Isso equivale a rodar `pixi global install fish`. Você também pode instalar vários pacotes de uma vez:

```sh
x pixi use fish jq  # Instalar o fish e o jq simultaneamente
```

**Ver as ferramentas instaladas:**

Quer ver quais pacotes do `pixi` você instalou globalmente?

```sh
x pixi use ls
```

Isso lista todos os pacotes instalados globalmente e suas dependências, equivalente a `pixi global ls`.

**Desinstalar ferramentas:**

Não precisa mais do `fish`?

```sh
x pixi unuse fish
```

Ou use o subcomando `use rm`:

```sh
x pixi use rm fish
```

Os dois métodos são equivalentes a `pixi global uninstall fish`, removendo-o do seu ambiente global.

## Controle da ativação do ambiente: `--activate` e `--deactivate`

Por padrão, o `x pixi` faz a "ativação" depois da instalação, ou seja, adiciona o diretório `bin` do `pixi` (normalmente `~/.pixi/bin`) à sua variável de ambiente `PATH`, permitindo que você rode diretamente, de qualquer lugar, os comandos instalados via `pixi global install`.

::: warning
Se você quiser que as novas janelas de terminal não carreguem mais automaticamente o ambiente do `pixi` (por exemplo, para evitar possíveis conflitos de comandos), você pode usar o comando abaixo
:::

Se você quiser que as novas janelas de terminal não carreguem mais automaticamente o ambiente do `pixi` (por exemplo, para evitar possíveis conflitos de comandos), você pode usar:

```sh
x pixi --deactivate
```

Depois da execução, os novos Shells não vão incluir o path do `pixi`, e as ferramentas do `pixi` instaladas globalmente não poderão mais ser executadas diretamente.

Precisa reativar? Rode `x pixi --activate`.

O `x pixi` combina os recursos poderosos do `pixi` com a filosofia de conveniência do x-cmd, oferecendo uma solução de gerenciamento de pacotes fluida, eficiente e amigável. Seja você novo no `pixi` ou queira otimizar o seu fluxo de trabalho atual, o `x pixi` vale a pena.
