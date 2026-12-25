---
url: /pt-pt/mod/pixi/cookbook-1.md
---

# x pixi - Domine facilmente o Pixi, a ferramenta multiplataforma de gestão de pacotes

Para aficionados de linha de comandos que buscam eficiência e consistência multiplataforma, o `pixi` é uma excelente ferramenta baseada no poderoso ecossistema conda. O módulo `x pixi` vai além, buscando oferecer a ti uma experiências de `pixi` mais suave e inteligente. Ele não só lida automaticamente com a instalação e a ativação do `pixi`, como também otimiza a experiência de download para os utilizadores na China, introduzindo comandos convenientes como `la`, `use` etc., deixando a gestão de pacotes e a configuração de ambiente mais simples do que nunca.

<Terminal demo="/mod/pixi.en.json" size="large" />

## Primeira vez executando? O `x pixi` resolve tudo para ti!

Esquece as etapas de instalação tediosas! Quando tu executas pela primeira vez os comandos relacionados ao `x pixi`, ele deteta o ambiente automaticamente. Se o `pixi` ainda não estiver instalado, o `x pixi` descarrega, instala e ativa para ti. Para os utilizadores na China continental, ele também seleciona de forma inteligente a fonte de mirror mais rápida do Codeberg, encerrando a espera pelo download.

::: tip
Se tu só queres explorar o mundo do `pixi`, executa o `x pixi` diretamente para iniciar a interface interativa
:::

Se tu só queres explorar o mundo do `pixi`, basta executar:

```sh
x pixi
```

Isso abre uma interface interativa (baseada no `fzf`), que permite que tu:

1.  **Faz pesquisas difusas** pelo enorme número de pacotes compatíveis pelo `pixi`.
2.  **Pré-visualize** os detalhes dos pacotes em tempo real.
3.  **Escolhe rapidamente** os próximos passos, como ver detalhes, executar temporariamente, instalar globalmente etc.

**(Ilustração: a interface interativa de pesquisa e pré-visualização do fzf aberta pelo `x pixi`)**

Este navegador interativo é um excelente ponto de entrada para descobrir novas ferramentas e conhecer os detalhes dos pacotes.

## Gestão de pacotes: `use` e `unuse`

O `x pixi` traz os comandos `use` e `unuse` no estilo x-cmd, permitindo que tu giras de forma mais intuitiva os pacotes de software instalados globalmente pelo `pixi` (esses pacotes geralmente ficam no diretório `~/.pixi/bin`).

**Instalar ferramentas:**

Queres instalar o shell `fish` no teu ambiente de utilizador? Basta:

```sh
x pixi use fish
```

Isso equivale a executar `pixi global install fish`. Tu também podes instalar vários pacotes de uma vez:

```sh
x pixi use fish jq  # Instalar o fish e o jq simultaneamente
```

**Ver as ferramentas instaladas:**

Queres ver quais pacotes do `pixi` tu instalaste globalmente?

```sh
x pixi use ls
```

Isso lista todos os pacotes instalados globalmente e as suas dependências, equivalente a `pixi global ls`.

**Desinstalar ferramentas:**

Não precisas mais do `fish`?

```sh
x pixi unuse fish
```

Ou usa o subcomando `use rm`:

```sh
x pixi use rm fish
```

Os dois métodos são equivalentes a `pixi global uninstall fish`, removendo-o do teu ambiente global.

## Controlo da ativação do ambiente: `--activate` e `--deactivate`

Por defeito, o `x pixi` faz a "ativação" depois da instalação, ou seja, adiciona o diretório `bin` do `pixi` (normalmente `~/.pixi/bin`) à tua variável de ambiente `PATH`, permitindo que tu executes diretamente, de qualquer lugar, os comandos instalados via `pixi global install`.

::: warning
Se tu quiseres que as novas janelas de terminal não carreguem mais automaticamente o ambiente do `pixi` (por exemplo, para evitar possíveis conflitos de comandos), tu podes usar o comando abaixo
:::

Se tu quiseres que as novas janelas de terminal não carreguem mais automaticamente o ambiente do `pixi` (por exemplo, para evitar possíveis conflitos de comandos), tu podes usar:

```sh
x pixi --deactivate
```

Depois da execução, os novos Shells não vão incluir o path do `pixi`, e as ferramentas do `pixi` instaladas globalmente não poderão mais ser executadas diretamente.

Precisas de reativar? Executa `x pixi --activate`.

O `x pixi` combina os recursos poderosos do `pixi` com a filosofia de conveniência do x-cmd, oferecendo uma solução de gestão de pacotes fluida, eficiente e amigável. Sejas tu novo no `pixi` ou queira otimizar o teu fluxo de trabalho atual, o `x pixi` vale a pena.
