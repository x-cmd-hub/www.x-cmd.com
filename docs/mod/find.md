---
url: /mod/find.md
---
# x find

100% native find compatible, auto-prunes noise dirs to speed up search. Excludes hidden dirs, node_modules and __pycache__ by default. Under $HOME, auto-excludes platform dirs to avoid permission dialogs.


::: tip
Note! Three prune dimensions : (1) Hidden dirs — the main noise source. .* blanket rule, --unhide to exempt specific dirs; (2) Project noise — only node_modules, __pycache__ by default, --prune to add more; (3) HOME — auto-exclude platform dirs (macOS: Applications/Library etc) to avoid permission dialogs, only active when start root is $HOME, --no-homeprune to disable.
:::

::: tip
--prune and --unhide support : separator for multiple values: --prune vendor:venv is equivalent to --prune vendor --prune venv.
:::

::: tip
For git projects, prefer git ls-files and git grep for faster indexed search. For system-wide search, use mdfind (macOS) or locate (Linux).
:::

::: tip
Use x bfind for BFS (breadth-first) search — shares the same prune rules, results sorted by depth (shallow first). Default depth 3, adjustable with -d.
:::

::: tip
Principle: find ROOT ! \( [hidden dir control] -prune -o &lt;item1&gt; -prune -o &lt;item2&gt; -prune ... \) [user expression]. Three dimensions is a thinking model — --prune accepts any dir name including hidden ones, generating a separate prune condition. If both --unhide and --prune target the same hidden dir, it still gets pruned.
:::


## Examples

Search .ts files (auto prune hidden dirs + noise)

```sh
x find . -name "*.ts"
```

Keep .vscode .claude, find json files

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

Add build and release to prune list

```sh
x find --prune build:release -- . -name "*.go"
```

HOME find json, disable HOME prune

```sh
x find --no-homeprune ~ -name "*.json"
```

Reset prune list, exclude release and build dirs

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

All three dimensions off, equivalent to raw find

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## Usage

```sh
x find
```