---
url: /pt-pt/mod/pixi.md
---
# x pixi

O Pixi é um gestor de pacotes multiplataforma e multilingue e uma ferramenta de fluxo de trabalho construída sobre o ecossistema conda. O seu site oficial é https://prefix.dev/

Este módulo tenta primeiro usar qualquer instalação do Pixi disponível no ambiente atual. Se não for encontrada nenhuma, executa automaticamente `x pixi --install` para a instalar e ativar.

Este módulo foi concebido principalmente para otimizar a experiência do utilizador ao instalar e usar o Pixi, por exemplo usando o espelho do Pixi no Codeberg para melhorar a experiência de descarregamento dos utilizadores na China.

Além disso, introduz o comando `la` para pesquisar e visualizar interativamente os pacotes instaláveis do Pixi e oferece comandos ao estilo x-cmd como `use` e `unuse` para gerir pacotes globais no ambiente do utilizador atual.

## Exemplos

Instalar o shell fish e o jq no ambiente do utilizador. Equivalente a `pixi global install fish jq`

```sh
x pixi use fish jq
```

Listar os pacotes e as dependências no ambiente do utilizador.

```sh
x pixi use ls
```

Usa a aplicação interativa para pesquisar todos os pacotes disponíveis

```sh
x pixi
```

Instalar o comando yq globalmente usando o pixi

```sh
x pixi g install yq
```

Ativar o pixi no ambiente do utilizador atual.

```sh
x pixi --activate
```

Ativar o pixi no ambiente do utilizador atual.

```sh
x pixi --deactivate
```

Instalar o pixi (por defeito, a versão mais recente)

```sh
x pixi --upgrade
```

Instalar o pixi (por defeito, a versão mais recente)

```sh
x pixi --install
```
## Introdução



O módulo `x pixi` é uma ferramenta melhorada para os comandos do pixi, implementada pela equipa do x-cmd com o posix shell. Ela otimiza a experiência de instalação e de uso dos comandos do pixi da seguinte forma:
1. Fornece a funcionalidade de autocompletar para o advise. Para os utilizadores na China, também oferecemos uma versão localizada do advise.
2. Para os utilizadores na China, considerando os problemas de rede ao aceder ao GitHub, usamos um mirror no Codeberg para ajudar os utilizadores a descarregar e instalar o pixi rapidamente.
3. Fornece a funcionalidade de pesquisa de documentos. Tem suporte a procurar, pela linha de comandos, o conteúdo de documentos no site pixi.sh, para que os utilizadores obtenham rapidamente a documentação do comando pixi desejado.
4. Fornece o comando `la`. Num ambiente interativo, ele usa o `fzf` como framework interativo, ajudando os utilizadores a encontrar rapidamente o software desejado e ver as informações do software.



## prefix-dev/pixi



O [`pixi`](https://github.com/prefix-dev/pixi) é uma ferramenta de gestão de pacotes e de workflow desenvolvida em Rust pela [equipa prefix-dev](https://github.com/prefix-dev). Ele pode descarregar e instalar várias ferramentas de software (como Python, Git, Vim, jq etc.) e gerir ambientes de projeto, dependências, tarefas e muito mais.



Construído sobre o ecossistema Conda, o `pixi` é compatível tanto com o ecossistema Conda quanto com o PyPI. Comparado ao Conda, o `pixi` é compilado num único ficheiro executável, oferecendo resolução de dependências mais rápida e instalação de pacotes mais rápida, menor uso de memória e capacidades de gestão de projeto mais completas. É uma excelente escolha para utilizadores do Conda que procuram uma solução leve e eficiente.

## Utilização

```sh
x pixi [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o subcomando ou as opções de `pixi` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x pixi unuse](/pt-pt/mod/pixi/unuse.md) | Desinstalar o pacote de software no ambiente do utilizador. Equivalente a `x pixi use rm` ou `pixi global uninstall`. |
| [x pixi use](/pt-pt/mod/pixi/use.md) | Gestão de pacotes de software no ambiente do utilizador. Por defeito, equivale a executar `x pixi use add <pkg> [pkg...]` ou `pixi global install <pkg> [pkg...]`. |
| [x pixi --install](/pt-pt/mod/pixi/--install.md) | Instalar a versão especificada do pixi |
| [x pixi --uninstall](/pt-pt/mod/pixi/--uninstall.md) | Desinstalar o pixi e remover os dados relacionados (o diretório .pixi no diretório HOME). |
| [x pixi --activate](/pt-pt/mod/pixi/--activate.md) | Ativar o pixi, permitindo que o software instalado globalmente seja executado diretamente |
| [x pixi --deactivate](/pt-pt/mod/pixi/--deactivate.md) | Com o pixi desativado, o shell iniciado de novo não carrega automaticamente as variáveis de ambiente do pixi, como o PATH. Isto significa que qualquer software instalado globalmente através do pixi fica inacessível. |
| [x pixi --upgrade](/pt-pt/mod/pixi/--upgrade.md) | Atualizar o pixi para a versão mais recente. |
| [x pixi la](/pt-pt/mod/pixi/la.md) | Listar os pacotes suportados pelo pixi |
| [x pixi ddgo](/pt-pt/mod/pixi/ddgo.md) | Pesquisar o conteúdo especificado no site pixi.sh |
| [x pixi --](/pt-pt/mod/pixi/--.md) | Executar o comando pixi diretamente |
