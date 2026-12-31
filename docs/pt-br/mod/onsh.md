---
url: /pt-br/mod/onsh.md
---
# x onsh

xonsh é um shell orientado por Python que permite aos usuários misturar comandos de Python e de shell na linha de comando.

Este módulo oferece principalmente suporte para invocar o conjunto de ferramentas x-cmd no xonsh; e adiciona funções como pesquisar no site oficial ( xon.sh ) , usar sem instalação e gerar comandos xonsh com um LLM.


::: tip No xonsh, como `@<name>` é interpretado como uma anotação, quando nenhum parâmetro é fornecido (por exemplo, `@gemini`), o xonsh aguardará que a função seja decorada.
Os usuários podem digitar `;` para evitar esse problema, como `@gemini ;`.
:::


## Exemplo

Modificar o arquivo $HOME/.xonshrc para introduzir o kit de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula etc.) no ambiente xonsh.

```sh
x onsh setup
```

Pesquisar no site xon.sh conteúdos relacionados a "alias" e exibir os resultados em formato de tabela interativa.

```sh
x onsh : alias
```

Iniciar o xonsh. Se o xonsh ainda não estiver instalado localmente, ele será instalado e usado automaticamente pelo sistema de pacotes x-cmd (esse processo não afetará suas variáveis de ambiente nem suas dependências).

```sh
x onsh
```

## Uso

```sh
x onsh [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o subcomando ou as opções do `xonsh` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | Modificar o arquivo $HOME/.xonshrc para introduzir o conjunto de ferramentas x-cmd no ambiente xonsh |
| [x onsh ddgo](#x-onsh-ddgo) | Pesquisar no site xon.sh o conteúdo especificado |


### x onsh setup

Modificar o arquivo $HOME/.xonshrc para introduzir o conjunto de ferramentas x-cmd no ambiente xonsh


- **Uso**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

Pesquisar no site xon.sh o conteúdo especificado


- **Uso**:

```sh
x onsh ddgo|: <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
