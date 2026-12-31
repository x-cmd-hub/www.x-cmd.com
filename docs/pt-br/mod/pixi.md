---
url: /pt-br/mod/pixi.md
---
# x pixi

O Pixi é um gerenciador de pacotes multiplataforma e multilíngue e uma ferramenta de fluxo de trabalho construída sobre o ecossistema conda. Seu site oficial é https://prefix.dev/

Este módulo primeiro tenta usar qualquer instalação do Pixi disponível no ambiente atual. Se nenhuma for encontrada, ele executa automaticamente `x pixi --install` para instalá-la e ativá-la.

Este módulo foi projetado principalmente para otimizar a experiência do usuário ao instalar e usar o Pixi, como usar o espelho do Pixi no Codeberg para melhorar a experiência de download para usuários na China.

Além disso, ele introduz o comando `la` para pesquisar e visualizar interativamente os pacotes instaláveis do Pixi e oferece comandos no estilo x-cmd como `use` e `unuse` para gerenciar pacotes globais no ambiente do usuário atual.

## Exemplo

Instalar o shell fish e o jq no ambiente do usuário. Equivalente a `pixi global install fish jq`

```sh
x pixi use fish jq
```

Listar os pacotes e as dependências no ambiente do usuário.

```sh
x pixi use ls
```

Use o aplicativo interativo para pesquisar todos os pacotes disponíveis

```sh
x pixi
```

Instalar o comando yq globalmente usando o pixi

```sh
x pixi g install yq
```

Ativar o pixi no ambiente do usuário atual.

```sh
x pixi --activate
```

Ativar o pixi no ambiente do usuário atual.

```sh
x pixi --deactivate
```

Instalar o pixi (por padrão, a versão mais recente)

```sh
x pixi --upgrade
```

Instalar o pixi (por padrão, a versão mais recente)

```sh
x pixi --install
```
## Introdução



O módulo `x pixi` é uma ferramenta aprimorada para os comandos do pixi, implementada pela equipe do x-cmd com o posix shell. Ela otimiza a experiência de instalação e de uso dos comandos do pixi da seguinte forma:
1. Fornece a funcionalidade de autocompletar para o advise. Para os usuários na China, também oferecemos uma versão localizada do advise.
2. Para os usuários na China, considerando os problemas de rede ao acessar o Github, usamos um mirror no Codeberg para ajudar os usuários a baixar e instalar o pixi rapidamente.
3. Fornece a funcionalidade de busca de documentos. Suporta buscar, pela linha de comando, o conteúdo de documentos no site pixi.sh, para que os usuários obtenham rapidamente a documentação do comando pixi desejado.
4. Fornece o comando `la`. Em um ambiente interativo, ele usa o `fzf` como framework interativo, ajudando os usuários a encontrar rapidamente o software desejado e ver as informações do software.



## prefix-dev/pixi



O [`pixi`](https://github.com/prefix-dev/pixi) é uma ferramenta de gerenciamento de pacotes e de workflow desenvolvida em Rust pela [equipe prefix-dev](https://github.com/prefix-dev). Ele pode baixar e instalar várias ferramentas de software (como Python, Git, Vim, jq etc.) e gerenciar ambientes de projeto, dependências, tarefas e muito mais.



Construído sobre o ecossistema Conda, o `pixi` é compatível tanto com o ecossistema Conda quanto com o PyPI. Comparado ao Conda, o `pixi` é compilado em um único arquivo executável, oferecendo resolução de dependências mais rápida e instalação de pacotes mais rápida, menor uso de memória e capacidades de gerenciamento de projeto mais completas. É uma excelente escolha para usuários do Conda que procuram uma solução leve e eficiente.

## Uso

```sh
x pixi [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o subcomando ou as opções de `pixi` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x pixi unuse](/pt-br/mod/pixi/unuse.md) | Desinstalar o pacote de software no ambiente do usuário. Equivalente a `x pixi use rm` ou `pixi global uninstall`. |
| [x pixi use](/pt-br/mod/pixi/use.md) | Gerenciamento de pacotes de software no ambiente do usuário. Por padrão, equivale a executar `x pixi use add <pkg> [pkg...]` ou `pixi global install <pkg> [pkg...]`. |
| [x pixi --install](/pt-br/mod/pixi/--install.md) | Instalar a versão especificada do pixi |
| [x pixi --uninstall](/pt-br/mod/pixi/--uninstall.md) | Desinstalar o pixi e remover os dados relacionados (o diretório .pixi no diretório HOME). |
| [x pixi --activate](/pt-br/mod/pixi/--activate.md) | Ativar o pixi, permitindo que o software instalado globalmente seja executado diretamente |
| [x pixi --deactivate](/pt-br/mod/pixi/--deactivate.md) | Com o pixi desativado, o shell recém-iniciado não carregará automaticamente as variáveis de ambiente do pixi, como o PATH. Isso significa que qualquer software instalado globalmente via pixi ficará inacessível. |
| [x pixi --upgrade](/pt-br/mod/pixi/--upgrade.md) | Atualizar o pixi para a versão mais recente. |
| [x pixi la](/pt-br/mod/pixi/la.md) | Listar os pacotes suportados pelo pixi |
| [x pixi ddgo](/pt-br/mod/pixi/ddgo.md) | Pesquisar o conteúdo especificado no site pixi.sh |
| [x pixi --](/pt-br/mod/pixi/--.md) | Executar o comando pixi diretamente |
