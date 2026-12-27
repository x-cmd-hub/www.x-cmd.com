---
url: /pt-pt/mod/bfind.md
---
# x bfind

Busca em largura que compartilha as regras de poda com x find, resultados rasos primeiro, ideal para exploração incremental


::: tip
Compartilha o mesmo modelo de poda de três dimensões do x find: (1) diretórios ocultos, (2) ruído do projeto, (3) diretórios de plataforma do HOME. Veja x find --help para detalhes.
:::

::: tip
A profundidade padrão é 3. Use --depth para ir mais fundo. Em projetos git, prefira git ls-files e git grep.
:::


## Exemplos

Busca BFS no diretório atual (3 camadas por padrão)

```sh
x bfind .
```

Busca de 5 camadas

```sh
x bfind --depth 5 .
```

Mostrar todos os resultados

```sh
x bfind --all .
```

Excluir vendor e target, encontrar arquivos .go

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

Busca em HOME, desativar a poda de HOME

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

Listar os arquivos encontrados pelo grep, primeiro os rasos

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x bfind --dfs2bfs](/pt-pt/mod/bfind/--dfs2bfs.md) | Reordenar os caminhos DFS da stdin para a ordem BFS |
