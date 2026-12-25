---
url: /pt-pt/mod/elv.md
---
# x elv

elvish é um novo shell escrito em Go, adequado para utilizadores que querem executar manipulação complexa de dados e interação na linha de comandos.

Este módulo fornece principalmente suporte para invocar o conjunto de ferramentas x-cmd no elvish; e adiciona funções como pesquisar no site oficial ( elv.sh ) , usar sem instalação e gerar comandos elvish com LLM.

## Exemplos

Introduzir o conjunto de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula, etc.) no ambiente elvish.

```sh
x elv --setup
```

Pesquisar no site elv.sh o conteúdo relacionado com "alias" e apresentar os resultados num formato de tabela interativa.

```sh
x elv : alias
```

Iniciar elvish. Se o elvish ainda não estiver instalado localmente, será instalado e usado automaticamente pelo sistema de pacotes x-cmd (este processo não afetará as tuas variáveis de ambiente nem as tuas dependências).

```sh
x elv
```

## Utilização

```sh
x elv [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o subcomando ou as opções de `elvish` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | Injetar o conjunto de ferramentas x-cmd no ambiente elvish, a predefinição é all. |
| [x elv ddgo](#x-elv-ddgo) | Pesquisar no site elv.sh o conteúdo especificado |


### x elv setup

Injetar o conjunto de ferramentas x-cmd no ambiente elvish, a predefinição é all.


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (Predefinição) Introduzir o conjunto de ferramentas x-cmd no ambiente elvish com um clique (introduzir os ficheiros a.elv e x.elv no diretório lib) e modificar o ficheiro $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd. |
| [x elv setup mod](#x-elv-setup-mod) | Injetar apenas o módulo melhorado do x-cmd no ambiente elvish (injetar os ficheiros a.elv e x.elv no diretório lib), mas não o injetar automaticamente no rc.elv (injetar apenas os ficheiros a.elv e x.elv no diretório lib). |
| [x elv setup rc](#x-elv-setup-rc) | Modificar apenas o ficheiro $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd (os ficheiros a.elv e x.elv no diretório lib não serão introduzidos automaticamente). |


### x elv setup all

(Predefinição) Introduzir o conjunto de ferramentas x-cmd no ambiente elvish com um clique (introduzir os ficheiros a.elv e x.elv no diretório lib) e modificar o ficheiro $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd.


- **Utilização**:

```sh
x elv setup|--setup all
```

### x elv setup mod

Injetar apenas o módulo melhorado do x-cmd no ambiente elvish (injetar os ficheiros a.elv e x.elv no diretório lib), mas não o injetar automaticamente no rc.elv (injetar apenas os ficheiros a.elv e x.elv no diretório lib).


- **Utilização**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

Modificar apenas o ficheiro $HOME/.config/elvish/rc.elv para introduzir o conjunto de ferramentas x-cmd (os ficheiros a.elv e x.elv no diretório lib não serão introduzidos automaticamente).


- **Utilização**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

Pesquisar no site elv.sh o conteúdo especificado


- **Utilização**:

```sh
x elv ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
