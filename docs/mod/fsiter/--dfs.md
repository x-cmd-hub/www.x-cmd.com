---
url: /mod/fsiter/--dfs.md
---
# x fsiter --dfs

Depth-first search traversal of directory tree

## Usage

```sh
x fsiter --dfs <#1> <#2> <#3> <#4>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Starting directory path |
| `#2` | Starting depth (default 0, current level) |
| `#3` | Maximum depth from starting depth (default 0 = only direct children) |
| `#4` | Callback command to execute for each item |
