---
url: /pt-pt/mod/pick.md
---
# x pick

Criar listas de seleção interativas baseadas em opções no terminal


::: tip
No ambiente zsh, às vezes precisas de especificar o comando da função de carregamento através de `___X_CMD_PICK_SHBIN_CODE`
:::


## Exemplos

Recolhe informações dos ficheiros e cria no terminal uma lista de seleção interativa com base no conteúdo contado

```sh
stat `ls | x pick`
```

Enumera o conteúdo do diretório "$___X_CMD_ROOT_MOD" e cria no terminal uma lista de seleção interativa com base no conteúdo enumerado

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

Cria no terminal uma lista de seleção interativa com base na enumeração, e podes selecionar até dois itens. Usa a tecla [Tab] para selecionar ou desselecionar

```sh
ls | x pick --limit 2
```

Cria no terminal uma lista de seleção interativa apresentada em duas colunas com base nas colunas do conteúdo enumerado

```sh
ls | x pick --col 2
```

Obter a lista de dados na variável ___X_CMD_PICK_DATA

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## Utilização

```sh
x pick
```