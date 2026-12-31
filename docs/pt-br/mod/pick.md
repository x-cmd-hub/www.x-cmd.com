---
url: /pt-br/mod/pick.md
---
# x pick

Criar listas de seleção interativas baseadas em opções no terminal


::: tip
No ambiente zsh, às vezes você precisa especificar o comando da função de carregamento por meio de `___X_CMD_PICK_SHBIN_CODE`
:::


## Exemplo

Coleta informações dos arquivos e cria no terminal uma lista de seleção interativa com base no conteúdo contado

```sh
stat `ls | x pick`
```

Enumera o conteúdo do diretório "$___X_CMD_ROOT_MOD" e cria no terminal uma lista de seleção interativa com base no conteúdo enumerado

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

Cria no terminal uma lista de seleção interativa com base na enumeração, e você pode selecionar até dois itens. Use a tecla [Tab] para selecionar ou desselecionar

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

## Uso

```sh
x pick
```