---
url: /pt-br/start/mod.md
---

# Módulos no X-CMD

Cada recurso do X-CMD é empacotado como um <u>módulo</u> em código shell/awk:

- Os módulos são carregados **sob demanda**, exceto os módulos centrais
- Implementados principalmente em POSIX Shell, para uma operação leve
- Os recursos críticos em performance usam wrappers de shell sobre binários open source

Invoque os módulos diretamente via `x <module-name>`. Os módulos mais comuns também oferecem chamadas diretas de função.

::::ul
:::li Compressão e descompressão: módulo zuz
- `x z` invoca `x zuz z` para comprimir arquivos conforme a extensão
- `x uz` extrai arquivos de qualquer formato
- [=> documentação do zuz](/pt-br/mod/zuz.md)
:::

:::li cd aprimorado: módulo cd
- Uma versão aprimorada do cd, parecida com o autojump e o z
- O `cd` invoca `x cd` para uma navegação flexível entre diretórios
- Defina o alias: `alias c='x cd'`
- [=> documentação do cd](/pt-br/mod/cd.md)
:::

:::li Troca de temas: módulo theme
`x theme` para selecionar temas, com suporte a bash/zsh/dash/ash
- [documentação do módulo theme](/pt-br/mod/theme.md)
- [início rápido do theme](/pt-br/theme/.md)
:::

:::li Gerenciamento de ambiente: módulo env
Combina nvm + pyenv + sdkman + direnv. Funcionalidade parecida com a do asdf, mas com outra implementação por baixo
- [documentação do módulo env](/pt-br/mod/env.md)
:::

:::li Gerenciamento de workspace: módulo ws
Oferece gerenciamento de ambiente de <sup>workspace</sup>, com variáveis de ambiente customizáveis e módulos de script dedicados
- [documentação do módulo ws](/pt-br/mod/ws.md)
:::
::::

## Módulos centrais: env e pkg

O X-CMD oferece download, uso e gerenciamento de toolchains multiversão:

- **env**: implementa a funcionalidade de gerenciamento de ambientes
- **pkg**: módulo wrapper amigável

O X-CMD não é um gerenciador de pacotes abrangente. Seus objetivos centrais:

1. Oferecer runtimes de desenvolvimento para deploy rápido de scripts (sem sudo, sem instalação manual)
2. Oferecer ferramentas comuns sem exigir privilégios de sudo
3. As ferramentas são multiplataforma, para facilitar o scripting multiplataforma

- documentação do módulo [env](/pt-br/mod/env.md)
- [lista do pkg](/pt-br/pkg/.md)

## Padrões de uso de software

::::ol
:::li Uso temporário
`x <software-name>` baixa e executa sob demanda, em **modo sem instalação**
- O software só pode ser invocado via `x <software-name>`
- Rápido e não polui o ambiente do usuário
:::

:::li Instalação no ambiente atual
`x env try jq` instala o jq no ambiente atual
- Pode ser invocado direto com `jq`
- Modifica as variáveis de ambiente do shell atual sem afetar outros shells
:::

:::li Instalação global
`x env use jq` para instalação global
- Os binários são acrescentados ao diretório bin do x-cmd
- Acrescentados automaticamente ao `$PATH`, disponíveis em todos os shells
:::
::::

::: warning Exceções de variáveis de ambiente
Alguns softwares exigem variáveis de ambiente adicionais depois da instalação, como versões mais antigas do Java que precisam de `JAVA_HOME`.

- As variáveis de ambiente são carregadas apenas no shell atual e nos shells iniciados depois
- Outros shells precisam reiniciar ou usar `x env boot java`
:::

## Mais módulos

A [=> lista de módulos](/pt-br/mod/.md) contém os módulos estáveis mais usados. Módulos não listados também estão disponíveis, mas a documentação ainda está pendente e os recursos podem mudar.

## Perguntas frequentes

:::details Quando os módulos em desenvolvimento serão lançados? {open}

Cerca de 200 módulos estão em desenvolvimento hoje. Por causa dos recursos limitados, só os módulos essenciais são publicados.
:::

:::details Como posso apoiar o trabalho do x-cmd? {open}

- [hub do x-cmd](https://hub.x-cmd.com) / [início rápido do hub](/pt-br/start/hub.md)
- [programa de patrocínio do x-cmd](/pt-br/support.md)
:::
