---
url: /mod/repo/starhistory.md
---
# x repo starhistory

Emit a star-history TSV (date	count) to TTY and append to ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv


::: tip
On owner repos: full stargazer walk, bucket by starredAt date, max index per date — recovers the full history. On non-owner repos, automatic fallback: just records the current stargazer_count + today's date; subsequent runs accumulate the time series.
:::

::: tip
File absent = rebuild mode; file present = append mode (fetch current stargazer_count and add one row for today). Multiple appends on the same date keep the max count.
:::


## Examples

First run: rebuild mode, full stargazer walk, write full history to TTY and the file

```sh
x repo starhistory x-bash/repo
```

Subsequent runs: append mode, add one row for today's stargazer_count

```sh
x repo starhistory x-bash/repo
```

Force rebuild (overwrite the existing file)

```sh
x repo starhistory --rebuild x-bash/repo
```

## Usage

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--rebuild` | Force full stargazer walk and rebuild the file (overwriting ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv); without it, append mode is used |
| `-h` | Show starhistory help |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | Repo id (e.g. x-cmd/install); accepts owner/repo, gh/owner/repo, github.com/owner/repo; trailing @wtname is stripped |


### x repo starhistory id

Repo id (e.g. x-cmd/install); accepts owner/repo, gh/owner/repo, github.com/owner/repo; trailing @wtname is stripped


- **Usage**:

```sh
x repo starhistory id
```