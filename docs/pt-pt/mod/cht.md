---
url: /pt-pt/mod/cht.md
---
# x cht

O conteúdo tem como fonte o cheat.sh. Em comparação com o documento de ajuda, este módulo oferece exemplos de uso abrangentes e concisos, fáceis de encontrar, semelhantes a "guias de referência".

## Exemplos

Exemplo: obter o guia de referência do comando ls

```sh
x cht ls
```

Exemplo: obter o guia de referência da linguagem Python

```sh
x cht python
```

Exemplo: obter exemplos relacionados a hello em Python

```sh
x cht python/hello
```

Exemplo: buscar guias de referência que contenham 'python'

```sh
x cht -s python
```

Exemplo: buscar 'python' recursivamente em todos os guias de referência

```sh
x cht -s -r python
```

Exemplo: buscar 'PYTHON' sem diferenciar maiúsculas de minúsculas

```sh
x cht -s -i PYTHON
```

Exemplo: pesquisar com '.py' como limite de palavra

```sh
x cht -s -b .py
```

Exemplo: obter um guia de referência de Python para iniciantes

```sh
x cht --learn python
```

Exemplo: obter uma coleção de dicas de uma linha em Python

```sh
x cht 1line python
```

Exemplo: obter uma coleção de exemplos peculiar de Python

```sh
x cht weirdness python
```

Exemplo: listar todos os guias de referência disponíveis

```sh
x cht -l
```

Exemplo: mostrar a introdução e o guia de uso do cheat.sh

```sh
x cht -i
```

## Utilização

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do comando, linguagem de programação e guias de referência (como python/hello) |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | Um conjunto de trechos de código de uma linha para linguagens de programação |
| `--weirdness` |  | Uma coleção de exemplos peculiares em linguagens de programação |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h`, `--help` | Mostrar a ajuda sobre como usar o módulo cht |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cht :intro](/pt-pt/mod/cht/:intro.md) | introdução ao cheat.sh, cobrindo as dúvidas de uso mais importantes |
| [x cht :list](/pt-pt/mod/cht/:list.md) | listar todos os guias de referência |
| [x cht --search](/pt-pt/mod/cht/--search.md) | Pesquisar uma palavra-chave |
| [x cht :learn](/pt-pt/mod/cht/:learn.md) | mostra um guia de referência «learn-x-in-minutes» ideal para começar com a linguagem |
| [x cht :h](/pt-pt/mod/cht/:h.md) | Obter o manual do utilizador do cheat.sh |
