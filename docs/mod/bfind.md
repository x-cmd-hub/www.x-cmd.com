---
url: /mod/bfind.md
---
# x bfind

Breadth-first search sharing prune rules with x find, shallow results first, ideal for incremental exploration


::: tip
Shares the same three-dimension prune model as x find: (1) hidden dirs, (2) project noise, (3) HOME platform dirs. See x find --help for details.
:::

::: tip
Default depth is 3. Use --depth to go deeper. For git projects, prefer git ls-files and git grep.
:::


## Examples

BFS search current directory (default 3 layers)

```sh
x bfind .
```

5-layer search

```sh
x bfind --depth 5 .
```

Show all results

```sh
x bfind --all .
```

Exclude vendor and target, find .go files

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

HOME search, disable HOME prune

```sh
x bfind --no-homeprune ~
```

All three dimensions off, raw find (BFS mode)

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

Convert DFS find output to BFS order

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

Reorder x find results by depth

```sh
x find . -type f | x bfind --dfs2bfs
```

List grep-matched files shallow-first

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bfind --dfs2bfs](/mod/bfind/--dfs2bfs.md) | Reorder DFS paths from stdin into BFS order |
