---
url: /mod/repo/card.md
---
# x repo card

Emit a repo scorecard: 1 GraphQL (carrying 24 aliased search counts + all-time totals) + 1 REST /stats/commit_activity, default --auto (TTY table / pipe YAML), API-only, no local clone touched


::: tip
`--verbose` delegates to `x repo loc`: on TTY it appends the same table after the scorecard, in YAML it appends `loc:` / `locTotal:` / `locPath:` (renamed so nothing collides with card's own `total:`). Without the flag card remains strictly API-only and never touches disk.
:::

::: tip
No local clone dependency: head / lastCommit / commit counts all come from the GitHub API, so the card runs on repos you haven't cloned yet — no need to `x repo <id>` first.
:::

::: tip
Pipe/redirect output is raw YAML; YAML 1.2 is a JSON superset for these scalar fields, so downstream extraction via `yq` works: e.g. `x repo card x-cmd/install | yq '.popularity'`.
:::

::: tip
YAML sections: `about:` (description / license / homepage / head / latest ver / collected-at), `timeline:` (created / last commit / last release date), `popularity:` (star / watcher / fork / release / contributor / pullRequest / issue), `language:` + `totalLine` (linguist bytes), `recent:` (release / merged PR / open PR / closed issue / open issue / commit counts over the last 30d / 60d / 90d / 180d / 360d / 720d windows), `total:` (the same six metrics over the repo's whole history).
:::

::: tip
**Reading the windowed metrics**: `mergedPR` / `openPR` / `closedIssue` / `openIssue` all filter on **creation time** (`created:>since`), while open / merged / closed is the state **at query time**, not a snapshot of the window's end. So `last180d openPR: 47` means "47 of the PRs opened in the last 180 days are still open now", not "there were 47 open PRs 180 days ago". Consequences: `openPR` / `openIssue` measure backlog, not flow — they rise monotonically with window length and converge on the current open total (the `total:` row); and `mergedPR + openPR + closed-unmerged = PRs created in that window`, the three being mutually exclusive but not exhaustive of each other.
:::

::: tip
**GitHub auth**: card needs a token to be reliable (anonymous GraphQL caps at 60 req/h). Token resolution order: `gh auth token`, then `$GH_TOKEN`, then `$GITHUB_TOKEN`.
:::


## Examples

Basic: default --auto renders a colored table on TTY, YAML on pipe/redirect (6 fixed windows plus a total row)

```sh
x repo card jqlang/jq
```

With line counts: appends the x repo loc result (the only path that touches disk)

```sh
x repo card --verbose jqlang/jq
```

Extract the popularity section via yq

```sh
x repo card x-cmd/install | yq '.popularity'
```

Persist as YAML: --yml locks raw output, redirect to a file for downstream tooling

```sh
x repo card --yml x-cmd/install > card.yml
```

## Usage

```sh
x repo card [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--days` |  | Add one stats window of N days (default 90; the 30/60/180/360/720 windows are always present, and a duplicate value is collapsed) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tty` | Force colored table output |
| `--yml` | Force raw YAML output |
| `--auto` | Auto-select output format (default; TTY -&gt; --tty, pipe/redirect -&gt; --yml) |
| `--verbose`, `-v` | Append the x repo loc line counts (clones/updates the repo — card's only path that touches disk) |
| `-h` | Show card help |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo card id](#x-repo-card-id) | Repo id (e.g. x-cmd/install); accepts owner/repo, gh/owner/repo, github.com/owner/repo; trailing @wtname is stripped |


### x repo card id

Repo id (e.g. x-cmd/install); accepts owner/repo, gh/owner/repo, github.com/owner/repo; trailing @wtname is stripped


- **Usage**:

```sh
x repo card id
```