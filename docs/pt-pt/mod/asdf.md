---
url: /pt-pt/mod/asdf.md
---
# x asdf

asdf é um gestor de versões extensível que suporta a instalação de vários ambientes de desenvolvimento e ferramentas de software, como Ruby, Node.js, Elixir e Erlang.


::: tip
O ecossistema asdf depende dos comandos git, pelo que, se o git não estiver disponível no teu ambiente, a instalação de certo software via asdf pode falhar.
:::

::: tip O módulo asdf suporta agora versões do asdf reescritas em Go (v0.16.0 e superiores).
Em comparação com a implementação anterior baseada em Bash (como a v0.15.0 e anteriores), a nova versão introduz alterações estruturais significativas.

Recomenda-se aos utilizadores que leiam o guia oficial de atualização para garantir uma transição tranquila: https://asdf-vm.com/guide/upgrading-to-v0-16.html
:::


## Exemplos

Abrir a aplicação interativa, pesquisar software e avançar com a instalação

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

## Utilização

```sh
x asdf [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende os subcomandos ou opções do `asdf` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x asdf --install](/pt-pt/mod/asdf/--install.md) | Instalar a versão especificada do asdf |
| [x asdf --uninstall](/pt-pt/mod/asdf/--uninstall.md) | Desinstalar o asdf e remover os dados relacionados (o diretório .asdf no diretório HOME). |
| [x asdf --activate](/pt-pt/mod/asdf/--activate.md) | Ativar o asdf, permitindo que o software instalado globalmente seja executado diretamente |
| [x asdf --deactivate](/pt-pt/mod/asdf/--deactivate.md) | Com o asdf desativado, a nova shell não carrega automaticamente as variáveis de ambiente do asdf, como o PATH. Isto significa que qualquer software instalado globalmente pelo asdf ficará inacessível. |
| [x asdf --upgrade](/pt-pt/mod/asdf/--upgrade.md) | Atualizar o Asdf para a versão mais recente. |
| [x asdf ls](/pt-pt/mod/asdf/ls.md) | Listar o software instalado |
| [x asdf lr](/pt-pt/mod/asdf/lr.md) | Listar o software instalável |
| [x asdf use](/pt-pt/mod/asdf/use.md) | Descarregar o plugin do pacote especificado, instalar a versão indicada e defini-la como versão global. (Funcionalidade melhorada, equivalente a plugin add + install + set --home) |
| [x asdf unuse](/pt-pt/mod/asdf/unuse.md) | Desinstalar o pacote especificado e remover o respetivo plugin. (equivalente a plugin remove) |
| [x asdf ddgo](/pt-pt/mod/asdf/ddgo.md) | Pesquisar informações sobre software nos repositórios oficiais do GitHub usando o DuckDuckGo |
| [x asdf ddgoai](/pt-pt/mod/asdf/ddgoai.md) | Resumir a lista de conteúdos sobre software asdf usando o DuckDuckGo e o módulo de IA |
| [x asdf --](/pt-pt/mod/asdf/--.md) | Executar o comando asdf diretamente |
