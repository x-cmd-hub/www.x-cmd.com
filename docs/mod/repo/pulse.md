---
url: /mod/repo/pulse.md
---
# x repo pulse

Emit a 9-column metric-snapshot TSV (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) at 53 historical bucket dates (10 yearly + 12 monthly + 31 daily) to TTY and append to ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv


::: tip
vs `x repo card`: card outputs windowed deltas (e.g. last 30d PRs added); pulse outputs point-in-time snapshots at historical dates. card = delta, pulse = series.
:::

::: tip
Works on any repo (owner not required). GraphQL is split into 6 round-trips (4 search groups + metadata); rebuild is ~6 HTTP calls. Append mode emits only today's row.
:::

::: tip
The `commit` column is currently a 0 placeholder (the /stats/commit_activity fetch was deferred from this refactor). A separate story will wire it up.
:::

::: tip
File absent = rebuild mode; file present = append mode. Re-appending the same date keeps the existing row (dedup).
:::


## Examples

First run: rebuild mode, writes 53 bucket-date snapshots

```sh
x repo pulse x-bash/repo
```

Subsequent runs: append mode, add one row for today's snapshot

```sh
x repo pulse x-bash/repo
```

Works on non-owner repos too: snapshots are derived from search API deltas

```sh
x repo pulse BurntSushi/ripgrep
```

## Usage

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | Show pulse help |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | Repo id (e.g. x-cmd/install); accepts owner/repo, gh/owner/repo, github.com/owner/repo; trailing @wtname is stripped |


### x repo pulse id

Repo id (e.g. x-cmd/install); accepts owner/repo, gh/owner/repo, github.com/owner/repo; trailing @wtname is stripped


- **Usage**:

```sh
x repo pulse id
```