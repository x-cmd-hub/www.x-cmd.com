---
url: /pt-pt/mod/tcsh.md
---
# x tcsh

O tcsh é essencialmente a shell C com conclusão programável da linha de comandos, edição da linha de comandos e alguns outros recursos.

Este módulo oferece principalmente suporte para invocar o conjunto de ferramentas x-cmd no tcsh; e adiciona recursos como conversar com @gpt e ChatGPT e gerar comandos tcsh com LLMs.

## Exemplos

Modificar o ficheiro $HOME/.tcshrc para introduzir o conjunto de ferramentas x-cmd (incluindo o comando x, o comando c, @gpt, o comando vírgula etc.) no ambiente tcsh.

```sh
x tcsh setup
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | Injetar o x-cmd no ambiente tcsh |


### x tcsh setup

Injetar o x-cmd no ambiente tcsh


- **Utilização**:

```sh
x tcsh setup|--setup
```