---
url: /pt-pt/mod/onsh.md
---
# x onsh

xonsh é um shell baseado em Python que permite aos utilizadores misturar comandos de Python e de shell na linha de comandos.

Este módulo oferece principalmente suporte para invocar o conjunto de ferramentas x-cmd no xonsh; e acrescenta funções como pesquisar no site oficial ( xon.sh ) , usar sem instalação e gerar comandos xonsh com um LLM.


::: tip No xonsh, como `@<name>` é interpretado como uma anotação, quando não é fornecido nenhum parâmetro (por exemplo, `@gemini`), o xonsh fica à espera de que a função seja decorada.
Os utilizadores podem escrever `;` para evitar este problema, como em `@gemini ;`.
:::


## Exemplos

Modificar o ficheiro $HOME/.xonshrc para introduzir o kit de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula, etc.) no ambiente xonsh.

```sh
x onsh setup
```

Pesquisar no site xon.sh conteúdos relacionados com "alias" e apresentar os resultados em formato de tabela interativa.

```sh
x onsh : alias
```

Iniciar o xonsh. Se o xonsh ainda não estiver instalado localmente, será instalado e usado automaticamente através do sistema de pacotes x-cmd (este processo não afetará as tuas variáveis de ambiente nem as tuas dependências).

```sh
x onsh
```

## Utilização

```sh
x onsh [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende o subcomando ou as opções do `xonsh` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | Modificar o ficheiro $HOME/.xonshrc para introduzir o conjunto de ferramentas x-cmd no ambiente xonsh |
| [x onsh ddgo](#x-onsh-ddgo) | Pesquisar no site xon.sh o conteúdo especificado |


### x onsh setup

Modificar o ficheiro $HOME/.xonshrc para introduzir o conjunto de ferramentas x-cmd no ambiente xonsh


- **Utilização**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

Pesquisar no site xon.sh o conteúdo especificado


- **Utilização**:

```sh
x onsh ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
