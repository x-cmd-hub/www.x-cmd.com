---
url: /pt-br/mod/asdf.md
---
# x asdf

asdf é um gerenciador de versões extensível que suporta a instalação de vários ambientes de desenvolvimento e ferramentas de software como Ruby, Node.js, Elixir e Erlang.


::: tip
O ecossistema asdf depende dos comandos git, portanto, se o git não estiver disponível no seu ambiente, a instalação de certos softwares via asdf pode falhar.
:::

::: tip O módulo asdf agora suporta versões do asdf reescritas em Go (v0.16.0 e acima).
Comparado à implementação anterior baseada em Bash (como v0.15.0 e anteriores), a nova versão introduz mudanças estruturais significativas.

Recomenda-se aos usuários lerem o guia oficial de atualização para garantir uma transição tranquila: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Exemplo

Abrir o aplicativo interativo, pesquisar softwares e prosseguir com a instalação

```sh
x asdf
```

Instalar e usar o Node.js no ambiente global

```sh
x asdf use nodejs
```

Desinstalar o Node.js instalado

```sh
x asdf unuse nodejs
```

Desativar o asdf, para que o software instalado pelo asdf não possa ser executado diretamente

```sh
x asdf --deactivate
```

## Uso

```sh
x asdf [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `asdf` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x asdf --install](/pt-br/mod/asdf/--install.md) | Instalar a versão especificada do asdf |
| [x asdf --uninstall](/pt-br/mod/asdf/--uninstall.md) | Desinstalar o asdf e remover os dados relacionados (o diretório .asdf no diretório HOME). |
| [x asdf --activate](/pt-br/mod/asdf/--activate.md) | Ativar o asdf, permitindo que o software instalado globalmente seja executado diretamente |
| [x asdf --deactivate](/pt-br/mod/asdf/--deactivate.md) | Com o asdf desativado, o novo shell não carregará automaticamente as variáveis de ambiente do asdf, como o PATH. Isso significa que qualquer software instalado globalmente pelo asdf ficará inacessível. |
| [x asdf --upgrade](/pt-br/mod/asdf/--upgrade.md) | Atualizar o Asdf para a versão mais recente. |
| [x asdf ls](/pt-br/mod/asdf/ls.md) | Listar softwares instalados |
| [x asdf lr](/pt-br/mod/asdf/lr.md) | Listar softwares instaláveis |
| [x asdf use](/pt-br/mod/asdf/use.md) | Baixar o plugin do pacote especificado, instalar a versão indicada e defini-la como a versão global. (Funcionalidade aprimorada, equivalente a plugin add + install + set --home) |
| [x asdf unuse](/pt-br/mod/asdf/unuse.md) | Desinstalar o pacote especificado e remover seu plugin. (equivalente a plugin remove) |
| [x asdf ddgo](/pt-br/mod/asdf/ddgo.md) | Pesquisar informações relacionadas a software nos repositórios oficiais do GitHub usando DuckDuckGo |
| [x asdf ddgoai](/pt-br/mod/asdf/ddgoai.md) | Resumir a lista de conteúdos sobre software asdf usando DuckDuckGo e o módulo de IA |
| [x asdf --](/pt-br/mod/asdf/--.md) | Executar o comando asdf diretamente |
