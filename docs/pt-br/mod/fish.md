---
url: /pt-br/mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) é um shell de linha de comando inteligente e amigável.

Este módulo tem como principal objetivo oferecer suporte para invocar o conjunto de ferramentas x-cmd no fish; e acrescenta funcionalidades como pesquisar no site oficial ( fishshell.com ) , usar sem instalação (TODO) e gerar comandos do fish com uma LLM.

## Exemplo

Pesquisar conteúdo sobre alias no site oficial fishshell.com e exibir os resultados da pesquisa

```sh
x fish : alias
```

Modificar o arquivo $HOME/.config/fish/config.fish para introduzir o conjunto de ferramentas x-cmd no ambiente do fish ; Após a conclusão, os usuários podem usar o conjunto de ferramentas x-cmd no fish (comando x, comando c, @gpt, comando vírgula, etc.)

```sh
x fish setup
```

## Uso

```sh
x fish [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | Estende subcomandos ou opções do `fish` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | Injetar o x-cmd no ambiente do fish |
| [x fish ddgo](#x-fish-ddgo) | Pesquisar informações relevantes no site fishshell.com |


### x fish setup

Injetar o x-cmd no ambiente do fish


- **Uso**:

```sh
x fish setup|--setup
```

### x fish ddgo

Pesquisar informações relevantes no site fishshell.com


- **Uso**:

```sh
x fish ddgo|: <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | conteúdo |
