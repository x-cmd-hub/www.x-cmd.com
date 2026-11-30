---
url: /mod/skill/ls-remote.md
---
# x skill ls-remote

List all available skills from remote repository


::: tip Data sources: x-cmd modules (x-mod/*), awesome skill list, GitHub repos (--github).
Data auto-refreshes every 7 days. Use 'x skill update' to force refresh.
:::


## Examples

Example: list all skills in TSV format

```sh
x skill lr --tsv
```

Example: list skills from GitHub repository

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Usage

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | Output in CSV format |
| `--tsv` | Output in TSV format |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | List skills from GitHub repository |


### x skill ls-remote --github

List skills from GitHub repository


- **Usage**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GitHub repository URL |
