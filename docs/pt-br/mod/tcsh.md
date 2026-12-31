---
url: /pt-br/mod/tcsh.md
---
# x tcsh

O tcsh é essencialmente o shell C com conclusão de linha de comando programável, edição de linha de comando e alguns outros recursos.

Este módulo oferece principalmente suporte para invocar o conjunto de ferramentas x-cmd no tcsh; e adiciona recursos como conversar com @gpt e ChatGPT e gerar comandos tcsh com LLMs.

## Exemplo

Modificar o arquivo $HOME/.tcshrc para introduzir o conjunto de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula etc.) no ambiente tcsh.

```sh
x tcsh setup
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | Injetar o x-cmd no ambiente tcsh |


### x tcsh setup

Injetar o x-cmd no ambiente tcsh


- **Uso**:

```sh
x tcsh setup|--setup
```