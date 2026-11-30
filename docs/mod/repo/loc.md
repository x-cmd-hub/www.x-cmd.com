---
url: /mod/repo/loc.md
---
# x repo loc

Count lines of code in the local clone (tokei)


::: tip
Division of labour with `x repo card`: card is API-only and never touches disk; loc is the one path that clones/updates and reads a working tree. Their language stats also measure different things — card's `language:` is GitHub linguist **bytes** on the default branch, loc is **physical lines** in the local tree. linguist skips vendored/generated paths that tokei counts, so the two are expected to disagree.
:::

::: tip
`total.code` is tokei's own Total and does **not** equal the sum of the language rows: code embedded in other files (fenced blocks in Markdown, ...) counts toward Total but not toward its host language. Total is the honest answer to "how many lines is this repo", so it is reported as-is rather than replaced with the tidier-looking sum.
:::

::: tip
A dirty working tree makes the refresh fail (the merge is blocked). That is not fatal: the tree is counted as it is on disk, the YAML gains a `stale: true` line, and the table header is annotated `(not refreshed)`. The `<id>@<wtname>` form never triggers a refresh at all — it counts that worktree as it stands.
:::


## Examples

Basic: default --auto renders a colored table on TTY, YAML on pipe/redirect

```sh
x repo loc jqlang/jq
```

Extract the total: code / comments / blanks / files via yq

```sh
x repo loc --yml x-bash/repo | yq '.total'
```

Count a worktree: @&lt;wtname&gt; targets that tree directly and skips the refresh

```sh
x repo loc x-bash/repo@feat~auth
```

## Usage

```sh
x repo loc [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tty` | Force colored table output |
| `--yml` | Force raw YAML output |
| `--auto` | Auto-select output format (default; TTY -&gt; --tty, pipe/redirect -&gt; --yml) |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo loc id](#x-repo-loc-id) | Repo id; resolved like every other x repo subcommand — owner/repo, gh/owner/repo, a /-prefixed fuzzy query, or &lt;id&gt;@&lt;wtname&gt; to target a worktree |


### x repo loc id

Repo id; resolved like every other x repo subcommand — owner/repo, gh/owner/repo, a /-prefixed fuzzy query, or &lt;id&gt;@&lt;wtname&gt; to target a worktree


- **Usage**:

```sh
x repo loc id
```