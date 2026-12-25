---
url: /pt-pt/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) é um shell de linha de comandos inteligente e amigável.

Este módulo tem como principal objetivo oferecer suporte para invocar o conjunto de ferramentas x-cmd no fish; e acrescenta funcionalidades como pesquisar no site oficial ( fishshell.com ) , usar sem instalação (TODO) e gerar comandos do fish com uma LLM.

## Exemplos

Pesquisar conteúdo sobre alias no site oficial fishshell.com e apresentar os resultados da pesquisa

```sh
x fish : alias
```

Modificar o ficheiro $HOME/.config/fish/config.fish para introduzir o conjunto de ferramentas x-cmd no ambiente do fish ; Após a conclusão, os utilizadores podem usar o conjunto de ferramentas x-cmd no fish (comando x, comando c, @gpt, comando vírgula, etc.)

```sh
x fish setup
```

## Utilização

```sh
x fish [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende subcomandos ou opções do `fish` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | Injetar o x-cmd no ambiente do fish |
| [x fish ddgo](#x-fish-ddgo) | Pesquisar informações relevantes no site fishshell.com |


### x fish setup

Injetar o x-cmd no ambiente do fish


- **Utilização**:

```sh
x fish setup|--setup
```

### x fish ddgo

Pesquisar informações relevantes no site fishshell.com


- **Utilização**:

```sh
x fish ddgo|: <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
