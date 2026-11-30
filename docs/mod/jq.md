---
url: /mod/jq.md
---
# x jq

jq is a lightweight JSON processing tool developed by Stephen Dolan in 2012.

`x jq` is an enhancement module based on the jq command, designed to improve the jq user experience. The specific enhancements are as follows:
1. Simplified jq command installation: If jq is not found in the current environment, `x jq` will download and install jq through the x-cmd pkg system in a way that does not affect the user's environment.
2. Provides the `repl` command: This offers an interactive way to read and explore JSON data using fzf.

## Examples

Example: Extract name field from JSON file

```sh
x jq '.name' data.json
```

Example: Iterate over each element in JSON array

```sh
x jq '.items[]' data.json
```

Example: Enable interactive mode to process x ascii output

```sh
x ascii --json | x jq r
```

Example: Enable interactive mode to process test.json

```sh
x jq r test.json
```

Example: Create a new JSON object

```sh
x jq -n '{"key":"value"}'
```

Example: Filter users with age greater than 18

```sh
x jq '.[] | select(.age > 18)' users.json
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jq open](/mod/jq/open.md) | Open the jqplay.org website in your browser. |
| [x jq repl](/mod/jq/repl.md) | Read and explore JSON data using an interactive JSON viewer |
| [x jq --cmd](/mod/jq/--cmd.md) | Run the jq command directly |
