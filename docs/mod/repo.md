---
url: /mod/repo.md
---
# x repo

Unify code repository clone paths for AI agents (default ~/.x-repo/&lt;provider&gt;/&lt;owner&gt;/&lt;name&gt;, shared across agents)


::: tip
Unless the user specifies otherwise or an existing convention applies, place new clones under the default layout — enabling cross-agent reuse, `x repo` discoverability, and future sync / shared cache acceleration.
:::

::: tip
Without format flag, interactive terminal opens csv app; pipe or redirect outputs TSV.
:::

::: tip
The bare holds the remote state (refs/remotes/origin/*), the worktrees hold the local state (refs/heads/*); update fetches into the former, fast-forwards every worktree, and pushes each worktree's branch to the remote; a worktree with uncommitted changes is asked about before the push (skipped and reported when there is no terminal to ask).
:::

::: tip
Open in tmux: `x repo t <id>` or `x tmux repo <id>`. The session is named `<provider>/<owner>/<name>` (github.com→gh, codeberg.org→cb, gitlab.com→gl, gitee.com→gt, bitbucket.org→bb).
:::


## Examples

Default: resolve then cd into the local repo; update-clones if missing

```sh
x repo x-bash/repo
```

Example: list all cloned repositories

```sh
x repo ls
```

Raw paths: provider/org/repo format, suitable for scripting

```sh
x repo ls --raw
```

TSV format: with headers, suitable for piping and awk

```sh
x repo ls --tsv
```

CSV format: suitable for spreadsheets and database import

```sh
x repo ls --csv
```

Resolve owner/name to the local path (owner contains sh, name contains re)

```sh
x repo which sh/re
```

which in fuzzy mode: a leading / routes through fuzzywhich

```sh
x repo which /sh/re
```

which in wt mode: @&lt;wtname&gt; resolves directly to the worktree path (wtname can be branch / tag / SHA / agent name / issue id)

```sh
x repo which x-bash/repo@feat~auth
```

Explicit cd: equivalent to the default x repo &lt;name&gt;

```sh
x repo cd x-bash/repo
```

shortcut for fresh: resolve then open in the fresh editor

```sh
x repo fe x-bash/repo
```

shortcut for code: resolve then open in vscode; update-clones if missing

```sh
x repo c x-bash/repo
```

shortcut for tmux: open (or create) session :gh/x-bash/repo

```sh
x repo t x-bash/repo
```

Batch: resolve each id and clone-or-update in turn

```sh
x repo update x-bash/repo x-bash/brew
```

Multi-repo workspace setup: clone-or-update each id and print resolved paths for ../&lt;sibling&gt; references

```sh
x repo prepare x-bash/repo x-bash/wsl
```

Repo scorecard: 1 GraphQL (carrying 16 aliased search counts) + 1 REST /stats/commit_activity, emits about/timeline/popularity/language/recent sections, fully API-driven — no local clone touched

```sh
x repo card x-cmd/install
```

Scorecard plus line counts: appends loc's CODE table after the card (clones/updates the repo)

```sh
x repo card --verbose jqlang/jq
```

Line counts: clone-or-update then count with tokei, listing code/comments/blanks/files per language sorted by code

```sh
x repo loc jqlang/jq
```

Default form: create-or-attach a worktree on branch feat/auth (new branch from HEAD if absent, attaches otherwise)

```sh
x repo wt x-bash/repo feat/auth
```

List all worktrees of the repo (bare + default wt + extras)

```sh
x repo wt ls x-bash/repo
```

Graceful remove (git worktree remove; bare's worktrees/ registry stays in sync)

```sh
x repo wt rm x-bash/repo feat/auth
```

Reuse a wt path: x repo which &lt;id&gt;@&lt;wtname&gt; resolves directly to the worktree

```sh
x repo which x-bash/repo@feat~auth
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo ls](/mod/repo/ls.md) | List all cloned code repositories |
| [x repo which](/mod/repo/which.md) | Resolve owner/name or provider/owner/name to a local clone path (a leading / uses fuzzywhich for fuzzy matching) |
| [x repo cd](/mod/repo/cd.md) | Resolve then cd into the local repo path (update-clones if missing) |
| [x repo fresh](/mod/repo/fresh.md) | Resolve then open the local repo in the fresh editor |
| [x repo code](/mod/repo/code.md) | Resolve then open the local repo in vscode (update-clones if missing) |
| [x repo tmux](/mod/repo/tmux.md) | Resolve then open a tmux session (naming follows x tmux repo; see tip) |
| [x repo update](/mod/repo/update.md) | Resolve each id; if a local clone exists, update every worktree and push its branch to the remote, otherwise clone; accepts multiple ids |
| [x repo prepare](/mod/repo/prepare.md) | Prepare a multi-repo local workspace; clone-or-update each id and print resolved paths |
| [x repo card](/mod/repo/card.md) | Emit a repo scorecard: 1 GraphQL (carrying 24 aliased search counts + all-time totals) + 1 REST /stats/commit_activity, default --auto (TTY table / pipe YAML), API-only, no local clone touched |
| [x repo starhistory](/mod/repo/starhistory.md) | Emit a star-history TSV (date	count) to TTY and append to ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv |
| [x repo pulse](/mod/repo/pulse.md) | Emit a 9-column metric-snapshot TSV (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) at 53 historical bucket dates (10 yearly + 12 monthly + 31 daily) to TTY and append to ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv |
| [x repo init](/mod/repo/init.md) | Push a bare from uninitialized to initialized: create the bare on demand when it is missing (clone the remote when reachable, otherwise create a local one), scaffold a minimal README, commit, push to main, then attach the default worktree |
| [x repo rm](/mod/repo/rm.md) | Remove a repo: drop every worktree with git worktree remove, then the bare (dangerous - the bare holds the only copy of the commits) |
| [x repo loc](/mod/repo/loc.md) | Count lines of code in the local clone (tokei) |
| [x repo wt](/mod/repo/wt.md) | Manage worktrees: create-or-attach (default), explicit create, list (ls), remove (rm); a thin worktree-only wrapper, does not fetch or merge |
