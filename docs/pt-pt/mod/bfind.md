---
url: /pt-pt/mod/bfind.md
---
# x bfind

Pesquisa em largura que partilha as regras de poda com o x find, resultados superficiais primeiro, ideal para exploração incremental


::: tip
Partilha o mesmo modelo de poda em três dimensões do x find: (1) diretórios ocultos, (2) ruído do projeto, (3) diretórios de plataforma do HOME. Vê x find --help para detalhes.
:::

::: tip
A profundidade predefinida é 3. Usa --depth para ir mais fundo. Em projetos git, prefere git ls-files e git grep.
:::


## Exemplos

Pesquisa BFS no diretório atual (3 níveis por predefinição)

```sh
x bfind .
```

Pesquisa de 5 níveis

```sh
x bfind --depth 5 .
```

Mostrar todos os resultados

```sh
x bfind --all .
```

Excluir vendor e target, encontrar ficheiros .go

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

Pesquisa em HOME, desativar a poda de HOME

```sh
x bfind --no-homeprune ~
```

Todas as três dimensões desligadas, find puro (modo BFS)

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

Converter a saída DFS do find para a ordem BFS

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

Reordenar os resultados do x find por profundidade

```sh
x find . -type f | x bfind --dfs2bfs
```

Listar os ficheiros encontrados pelo grep, os superficiais primeiro

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bfind --dfs2bfs](/pt-pt/mod/bfind/--dfs2bfs.md) | Reordenar os caminhos DFS do stdin para a ordem BFS |
