---
url: /pt-br/mod/elv.md
---
# x elv

elvish é um novo shell escrito em Go, adequado para usuários que querem executar manipulação complexa de dados e interação na linha de comando.

Este módulo fornece principalmente suporte para invocar o conjunto de ferramentas x-cmd no elvish; e adiciona funções como pesquisar no site oficial ( elv.sh ) , usar sem instalação e gerar comandos elvish com LLM.

## Exemplo

Introduzir o conjunto de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula, etc.) no ambiente elvish.

```sh
x elv --setup
```

Pesquisar no site elv.sh o conteúdo relacionado a "alias" e exibir os resultados em um formato de tabela interativa.

```sh
x elv : alias
```

Iniciar elvish. Se o elvish ainda não estiver instalado localmente, ele será instalado e usado automaticamente pelo sistema de pacotes x-cmd (este processo não afetará suas variáveis de ambiente nem suas dependências).

```sh
x elv
```

## Uso

```sh
x elv [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o subcomando ou as opções de `elvish` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | Injetar o conjunto de ferramentas x-cmd no ambiente elvish, por padrão é all. |
| [x elv ddgo](#x-elv-ddgo) | Pesquisar no site elv.sh pelo conteúdo especificado |


### x elv setup

Injetar o conjunto de ferramentas x-cmd no ambiente elvish, por padrão é all.


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (Padrão) Introduzir o conjunto de ferramentas x-cmd no ambiente elvish com um clique (introduzir os arquivos a.elv e x.elv no diretório lib) e modificar o arquivo $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd. |
| [x elv setup mod](#x-elv-setup-mod) | Injetar apenas o módulo aprimorado do x-cmd no ambiente elvish (injetar os arquivos a.elv e x.elv no diretório lib), mas não injetá-lo automaticamente no rc.elv (injetar apenas os arquivos a.elv e x.elv no diretório lib). |
| [x elv setup rc](#x-elv-setup-rc) | Modificar apenas o arquivo $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd (os arquivos a.elv e x.elv no diretório lib não serão introduzidos automaticamente). |


### x elv setup all

(Padrão) Introduzir o conjunto de ferramentas x-cmd no ambiente elvish com um clique (introduzir os arquivos a.elv e x.elv no diretório lib) e modificar o arquivo $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd.


- **Uso**:

```sh
x elv setup|--setup all
```

### x elv setup mod

Injetar apenas o módulo aprimorado do x-cmd no ambiente elvish (injetar os arquivos a.elv e x.elv no diretório lib), mas não injetá-lo automaticamente no rc.elv (injetar apenas os arquivos a.elv e x.elv no diretório lib).


- **Uso**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

Modificar apenas o arquivo $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd (os arquivos a.elv e x.elv no diretório lib não serão introduzidos automaticamente).


- **Uso**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

Pesquisar no site elv.sh pelo conteúdo especificado


- **Uso**:

```sh
x elv ddgo|: <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
