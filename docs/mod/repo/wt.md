---
url: /mod/repo/wt.md
---
# x repo wt

Manage worktrees: create-or-attach (default), explicit create, list (ls), remove (rm); a thin worktree-only wrapper, does not fetch or merge

## Examples

Default: create-or-attach on feat/auth (new branch from HEAD if absent, attaches otherwise)

```sh
x repo wt x-bash/repo feat/auth
```

List worktrees: bare + default wt + extras

```sh
x repo wt ls x-bash/repo
```

Graceful remove via git worktree remove; never rm -rf directly

```sh
x repo wt rm x-bash/repo feat/auth
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo wt create](#x-repo-wt-create) | Create a worktree for &lt;id&gt; on &lt;branch&gt; (explicit form); equivalent to the default x repo wt &lt;id&gt; &lt;branch&gt; |
| [x repo wt ls](#x-repo-wt-ls) | List all worktrees of &lt;id&gt; (bare + default wt + extras; the bare itself is not in git worktree list) |
| [x repo wt rm](#x-repo-wt-rm) | Graceful remove of the worktree for &lt;branch&gt; on &lt;id&gt;; uses git worktree remove and syncs bare's worktrees/ registry; never rm -rf directly |


### x repo wt create

Create a worktree for &lt;id&gt; on &lt;branch&gt; (explicit form); equivalent to the default x repo wt &lt;id&gt; &lt;branch&gt;


- **Usage**:

```sh
x repo wt create [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Repository id; accepts /-prefixed fuzzy query |
| `#2` | Branch on which to create or attach the worktree; created from HEAD if absent, attached otherwise |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | Show create help |


### x repo wt ls

List all worktrees of &lt;id&gt; (bare + default wt + extras; the bare itself is not in git worktree list)


- **Usage**:

```sh
x repo wt ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Repository id; accepts /-prefixed fuzzy query |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | Show ls help |


### x repo wt rm

Graceful remove of the worktree for &lt;branch&gt; on &lt;id&gt;; uses git worktree remove and syncs bare's worktrees/ registry; never rm -rf directly


- **Usage**:

```sh
x repo wt rm [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Repository id; accepts /-prefixed fuzzy query |
| `#2` | Branch name of the worktree to remove; must match an attached worktree, otherwise git errors |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | Show rm help |
